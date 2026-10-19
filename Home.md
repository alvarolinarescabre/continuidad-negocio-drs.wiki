# Continuidad del Negocio — Recuperación ante Desastres Gestionada con AWS Elastic Disaster Recovery (DRS)

## Objetivo

Con AWS Backup ya sabes restaurar *datos*: copias periódicas, RPO de horas y un RTO que depende de cuánto tardes en reconstruir el servidor alrededor de esa copia. Aquí vas a proteger un **servidor completo** con **AWS Elastic Disaster Recovery (DRS)**: un agente replica el disco a nivel de bloque, de forma continua, hacia otra región; cuando ocurre el desastre, DRS levanta una instancia EC2 lista para servir en minutos.

Al terminar habrás:

1. Inicializado DRS por API (sin pasar por el asistente de la consola).
2. Replicado un servidor de `eu-west-1` (Irlanda, "producción") hacia `eu-west-3` (París, "recuperación").
3. Ejecutado un **drill** (simulacro sin impacto) y medido RTO y RPO reales.
4. Simulado la caída de la región de origen y hecho un **failover** de verdad.
5. Eliminado **todos** los recursos, incluidos los que DRS crea por su cuenta y que CloudFormation no conoce.

## Backup frente a recuperación ante desastres

| | AWS Backup (snapshots periódicos) | AWS Elastic Disaster Recovery |
|---|---|---|
| Qué copia | Volúmenes / recursos, cada X horas | Bloques del disco, en continuo |
| RPO típico | Horas (la frecuencia del plan) | Segundos |
| RTO típico | Horas (restaurar + reconfigurar) | Minutos (DRS lanza la instancia) |
| Prueba de la recuperación | Restauración manual | **Drill** con un comando, sin parar el origen |
| Coste en reposo | Solo almacenamiento | Servidor de replicación pequeño + discos de staging |

No compiten: Backup te protege de borrados y corrupción (puedes volver a hace una semana); DRS te protege de perder el servidor o la región entera con una pérdida de datos mínima.

## Vocabulario de DRS

| Término | Qué es |
|---|---|
| **Source server** | El servidor protegido. Aparece en DRS en cuanto instalas el agente. |
| **AWS Replication Agent** | Proceso en el origen que captura las escrituras a nivel de bloque y las envía por **TCP 1500**. |
| **Staging area** | Subred de la región de recuperación donde viven los **servidores de replicación** (EC2 pequeñas) y sus volúmenes EBS de staging, más baratos que una réplica completa. |
| **Point-in-time (PIT)** | Snapshots que DRS toma de los volúmenes de staging según una política (cada 10 min, cada hora, cada día). Te permiten recuperar un instante anterior. |
| **Conversion server** | EC2 temporal que DRS lanza durante la recuperación para adaptar el disco (drivers, arranque) a EC2. Se borra sola. |
| **Drill** | Recuperación de prueba. La replicación sigue funcionando y el origen no se toca. |
| **Recovery instance** | La EC2 que DRS levanta en la región de recuperación, en un drill o en un failover real. |

## Arquitectura

```
        eu-west-1 (ORIGEN)                               eu-west-3 (RECUPERACION)
┌───────────────────────────────┐              ┌─────────────────────────────────────────────┐
│ VPC 10.130.0.0/16             │              │ VPC 10.131.0.0/16                           │
│                               │              │                                             │
│  ┌─────────────────────────┐  │  TCP 1500    │  Subred STAGING 10.131.1.0/24               │
│  │ EC2 "Servidor-Origen"   │──┼──────────────┼─▶ ┌──────────────────────┐                  │
│  │ httpd + pedidos.txt     │  │  (bloques)   │   │ Servidor replicacion │──▶ EBS staging   │
│  │ AWS Replication Agent   │──┼──────────────┼─▶ │ (lo gestiona DRS)    │     + snapshots  │
│  └─────────────────────────┘  │  TCP 443     │   └──────────────────────┘     PIT          │
│                               │  (control)   │            │                                │
└───────────────────────────────┘      ▲       │            │ start-recovery (drill/failover)│
                                       │       │            ▼                                │
                                   DRS API     │  Subred RECUPERACION 10.131.2.0/24          │
                                 eu-west-3     │   ┌──────────────────────┐                  │
                                               │   │ Recovery instance    │◀── curl :80      │
                                               │   │ (misma web y datos)  │                  │
                                               │   └──────────────────────┘                  │
                                               └─────────────────────────────────────────────┘
```

**IaC frente a CLI.** CloudFormation no tiene recursos para DRS, así que el reparto es este: con CloudFormation creas todo lo que es infraestructura "tuya" (roles IAM, VPCs, subredes, security groups y el servidor de origen); con la CLI configuras DRS (inicialización, plantillas de replicación y lanzamiento, agente, drills, failover y limpieza).

## Prerrequisitos

- AWS CLI v2 configurada con permisos de administrador sobre la cuenta (DRS solo puede inicializarlo un administrador).
- Una terminal bash (Linux, macOS o WSL) con `curl`.
- Una cuenta donde **DRS no se esté usando** en `eu-west-1` ni en `eu-west-3`. Si ya lo usas, el Paso 1 y el Paso 5 te lo avisan, y en la limpieza **no** debes borrar los roles ni las plantillas compartidas.
- Las tres plantillas de este repositorio en `plantillas/`. Ejecuta todos los comandos desde la raíz del repositorio.

## Paso 0: Variables de trabajo

```bash
export REGION_ORIGEN=eu-west-1
export REGION_DR=eu-west-3
export AWS_PAGER=""

export STACK_ROLES=Modulo13-DRS-Roles
export STACK_ORIGEN=Modulo13-DRS-Origen
export STACK_DR=Modulo13-DRS-Recuperacion

# Lee una salida (Output) de una pila: salida <pila> <region> <clave>
salida() {
  aws cloudformation describe-stacks --stack-name "$1" --region "$2" \
    --query "Stacks[0].Outputs[?OutputKey=='$3'].OutputValue" --output text
}

aws sts get-caller-identity --query "[Account, Arn]" --output text
```

## Paso 1: Roles IAM que necesita DRS

Cuando inicializas DRS desde la consola, el asistente crea seis roles por ti. Por API **tienen que existir antes** de llamar a `initialize-service`. Como IAM es global, los creas una vez y valen para todas las regiones.

Primero comprueba si ya existen (señal de que DRS se usó antes en la cuenta):

```bash
if aws iam get-role --role-name AWSElasticDisasterRecoveryReplicationServerRole >/dev/null 2>&1; then
  echo "Los roles de DRS YA existen: NO despliegues la pila de roles y NO los borres al final."
else
  echo "No existen: despliega la pila de roles."
fi
```

Si no existen, guarda como `plantillas/modulo13-drs-roles.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Modulo 13 - Roles IAM que AWS Elastic Disaster Recovery necesita para inicializarse (IAM es global)'

## ---------------------------------------------------------------------------
## Estos seis roles son los que la consola de DRS crea por ti en el asistente
## de "primera configuracion". Al inicializar por API (aws drs initialize-service)
## DEBEN existir antes; initialize-service crea despues el rol vinculado al
## servicio (AWSServiceRoleForElasticDisasterRecovery) y los instance profiles.
##
## Nombres y rutas fijos: DRS los busca exactamente con estos nombres en
## /service-role/. Por eso hace falta CAPABILITY_NAMED_IAM al desplegar.
## ---------------------------------------------------------------------------

Resources:

  ## ----- Roles que asume el propio servicio DRS -----
  AgentRole:
    Type: 'AWS::IAM::Role'
    Properties:
      RoleName: 'AWSElasticDisasterRecoveryAgentRole'
      Path: '/service-role/'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: 'drs.amazonaws.com' }
            Action: [ 'sts:AssumeRole', 'sts:SetSourceIdentity' ]
            Condition:
              StringLike:
                'sts:SourceIdentity': 's-*'
                'aws:SourceAccount': !Ref 'AWS::AccountId'
      ManagedPolicyArns:
        - !Sub 'arn:${AWS::Partition}:iam::aws:policy/service-role/AWSElasticDisasterRecoveryAgentPolicy'
      Tags:
        - { Key: Practica, Value: 'DRS' }

  FailbackRole:
    Type: 'AWS::IAM::Role'
    Properties:
      RoleName: 'AWSElasticDisasterRecoveryFailbackRole'
      Path: '/service-role/'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: 'drs.amazonaws.com' }
            Action: [ 'sts:AssumeRole', 'sts:SetSourceIdentity' ]
            Condition:
              StringLike:
                'sts:SourceIdentity': 'i-*'
                'aws:SourceAccount': !Ref 'AWS::AccountId'
      ManagedPolicyArns:
        - !Sub 'arn:${AWS::Partition}:iam::aws:policy/service-role/AWSElasticDisasterRecoveryFailbackPolicy'
      Tags:
        - { Key: Practica, Value: 'DRS' }

  ## ----- Roles para las instancias EC2 que DRS lanza por ti -----
  ReplicationServerRole:
    Type: 'AWS::IAM::Role'
    Properties:
      RoleName: 'AWSElasticDisasterRecoveryReplicationServerRole'
      Path: '/service-role/'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: 'ec2.amazonaws.com' }
            Action: 'sts:AssumeRole'
      ManagedPolicyArns:
        - !Sub 'arn:${AWS::Partition}:iam::aws:policy/service-role/AWSElasticDisasterRecoveryReplicationServerPolicy'
      Tags:
        - { Key: Practica, Value: 'DRS' }

  ConversionServerRole:
    Type: 'AWS::IAM::Role'
    Properties:
      RoleName: 'AWSElasticDisasterRecoveryConversionServerRole'
      Path: '/service-role/'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: 'ec2.amazonaws.com' }
            Action: 'sts:AssumeRole'
      ManagedPolicyArns:
        - !Sub 'arn:${AWS::Partition}:iam::aws:policy/service-role/AWSElasticDisasterRecoveryConversionServerPolicy'
      Tags:
        - { Key: Practica, Value: 'DRS' }

  RecoveryInstanceRole:
    Type: 'AWS::IAM::Role'
    Properties:
      RoleName: 'AWSElasticDisasterRecoveryRecoveryInstanceRole'
      Path: '/service-role/'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: 'ec2.amazonaws.com' }
            Action: 'sts:AssumeRole'
      ManagedPolicyArns:
        - !Sub 'arn:${AWS::Partition}:iam::aws:policy/service-role/AWSElasticDisasterRecoveryRecoveryInstancePolicy'
      Tags:
        - { Key: Practica, Value: 'DRS' }

  RecoveryInstanceWithLaunchActionsRole:
    Type: 'AWS::IAM::Role'
    Properties:
      RoleName: 'AWSElasticDisasterRecoveryRecoveryInstanceWithLaunchActionsRole'
      Path: '/service-role/'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: 'ec2.amazonaws.com' }
            Action: 'sts:AssumeRole'
      ManagedPolicyArns:
        - !Sub 'arn:${AWS::Partition}:iam::aws:policy/service-role/AWSElasticDisasterRecoveryRecoveryInstancePolicy'
        - !Sub 'arn:${AWS::Partition}:iam::aws:policy/AmazonSSMManagedInstanceCore'
      Tags:
        - { Key: Practica, Value: 'DRS' }

Outputs:
  ReplicationServerRoleArn:
    Value: !GetAtt ReplicationServerRole.Arn
```

Despliega (los roles tienen nombre fijo, por eso `CAPABILITY_NAMED_IAM`):

```bash
aws cloudformation deploy \
  --template-file plantillas/modulo13-drs-roles.yaml \
  --stack-name "$STACK_ROLES" \
  --capabilities CAPABILITY_NAMED_IAM \
  --region "$REGION_DR"
```

## Paso 2: Inicializa DRS en las dos regiones

En recuperación entre regiones de AWS, DRS debe estar inicializado **tanto en la región de origen como en la de destino**:

```bash
for R in "$REGION_DR" "$REGION_ORIGEN"; do
  echo "Inicializando DRS en $R..."
  aws drs initialize-service --region "$R"
done
```

`initialize-service` crea el rol vinculado al servicio y los *instance profiles* de los roles de EC2. Compruébalo:

```bash
aws iam get-role --role-name AWSServiceRoleForElasticDisasterRecovery --query "Role.Arn" --output text

aws iam list-instance-profiles \
  --query "InstanceProfiles[?starts_with(InstanceProfileName, 'AWSElasticDisasterRecovery')].InstanceProfileName" \
  --output table
```

> Apunta mentalmente estos instance profiles: los ha creado DRS, no CloudFormation, y en la limpieza tendrás que quitarlos tú antes de poder borrar los roles.

## Paso 3: Despliega el servidor de origen

Guarda como `plantillas/modulo13-drs-origen.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Modulo 13 - Region de ORIGEN: servidor de produccion que vamos a proteger con AWS DRS'

Parameters:
  AmiId:
    Type: 'AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>'
    ## Kernel 6.1 fijado a proposito: el agente de DRS compila un driver contra
    ## el kernel en ejecucion y solo soporta ciertas versiones de kernel.
    Default: '/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-6.1-x86_64'
  InstanceType:
    Type: String
    Default: 't3.small'
    Description: 'El agente necesita memoria: t3.micro (1 GiB) se queda corto'

Resources:

  OrigenVpc:
    Type: 'AWS::EC2::VPC'
    Properties:
      CidrBlock: '10.130.0.0/16'
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - { Key: Name, Value: 'Modulo13-DRS-Origen-VPC' }
        - { Key: Practica, Value: 'DRS' }

  InternetGateway:
    Type: 'AWS::EC2::InternetGateway'
    Properties:
      Tags:
        - { Key: Practica, Value: 'DRS' }

  AttachGateway:
    Type: 'AWS::EC2::VPCGatewayAttachment'
    Properties:
      VpcId: !Ref OrigenVpc
      InternetGatewayId: !Ref InternetGateway

  SubnetPublica:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref OrigenVpc
      CidrBlock: '10.130.1.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']
      MapPublicIpOnLaunch: true
      Tags:
        - { Key: Name, Value: 'Modulo13-DRS-Origen-Publica' }
        - { Key: Practica, Value: 'DRS' }

  PublicRouteTable:
    Type: 'AWS::EC2::RouteTable'
    Properties:
      VpcId: !Ref OrigenVpc
      Tags:
        - { Key: Practica, Value: 'DRS' }

  PublicRoute:
    Type: 'AWS::EC2::Route'
    DependsOn: AttachGateway
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: '0.0.0.0/0'
      GatewayId: !Ref InternetGateway

  SubnetRTAssoc:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref SubnetPublica
      RouteTableId: !Ref PublicRouteTable

  ## Solo HTTP de entrada (para comprobar la web). Sin SSH: administramos por SSM.
  ## La salida por defecto (todo) cubre lo que el agente necesita:
  ## TCP 443 hacia los endpoints de DRS/S3 y TCP 1500 hacia el servidor de replicacion.
  ServidorSecurityGroup:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: 'Servidor de origen - HTTP publico, sin SSH'
      VpcId: !Ref OrigenVpc
      SecurityGroupIngress:
        - { IpProtocol: 'tcp', FromPort: 80, ToPort: 80, CidrIp: '0.0.0.0/0' }
      Tags:
        - { Key: Practica, Value: 'DRS' }

  ## El agente de DRS en una EC2 se autentica con el instance profile:
  ## no hace falta crear access keys.
  ServidorRole:
    Type: 'AWS::IAM::Role'
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: 'ec2.amazonaws.com' }
            Action: 'sts:AssumeRole'
      ManagedPolicyArns:
        - !Sub 'arn:${AWS::Partition}:iam::aws:policy/AmazonSSMManagedInstanceCore'
        - !Sub 'arn:${AWS::Partition}:iam::aws:policy/service-role/AWSElasticDisasterRecoveryEc2InstancePolicy'
      Tags:
        - { Key: Practica, Value: 'DRS' }

  ServidorInstanceProfile:
    Type: 'AWS::IAM::InstanceProfile'
    Properties:
      Roles: [ !Ref ServidorRole ]

  ServidorOrigen:
    Type: 'AWS::EC2::Instance'
    Properties:
      ImageId: !Ref AmiId
      InstanceType: !Ref InstanceType
      SubnetId: !Ref SubnetPublica
      SecurityGroupIds: [ !GetAtt ServidorSecurityGroup.GroupId ]
      IamInstanceProfile: !Ref ServidorInstanceProfile
      MetadataOptions:
        HttpTokens: 'required'
      BlockDeviceMappings:
        - DeviceName: '/dev/xvda'
          Ebs:
            VolumeSize: 8
            VolumeType: 'gp3'
            DeleteOnTermination: true
      UserData:
        Fn::Base64: |
          #!/bin/bash
          set -euxo pipefail

          # httpd para la "aplicacion" + cabeceras del kernel EXACTAS del kernel
          # en ejecucion (el agente de DRS compila su driver contra ellas)
          dnf install -y httpd gcc make "kernel-devel-$(uname -r)"

          # Pagina que se regenera en CADA arranque leyendo IMDSv2:
          # en la instancia recuperada mostrara la region y el ID de destino.
          cat > /usr/local/bin/identidad-web.sh <<'EOF'
          #!/bin/bash
          TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
            -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
          md() { curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
            "http://169.254.169.254/latest/meta-data/$1"; }
          cat > /var/www/html/index.html <<HTML
          <h1>Tienda Modulo 13</h1>
          <p>Region: $(md placement/region)</p>
          <p>Zona: $(md placement/availability-zone)</p>
          <p>Instancia: $(md instance-id)</p>
          <p>Arranque: $(date -u +%Y-%m-%dT%H:%M:%SZ)</p>
          HTML
          EOF
          chmod +x /usr/local/bin/identidad-web.sh

          cat > /etc/systemd/system/identidad-web.service <<'EOF'
          [Unit]
          Description=Regenera index.html con la identidad de la instancia
          After=network-online.target
          Wants=network-online.target
          Before=httpd.service

          [Service]
          Type=oneshot
          ExecStart=/usr/local/bin/identidad-web.sh

          [Install]
          WantedBy=multi-user.target
          EOF

          # Datos "de negocio": un fichero que ira creciendo durante la practica
          echo "Pedido 0001 - $(date -u +%Y-%m-%dT%H:%M:%SZ) - creado al desplegar" > /var/www/html/pedidos.txt

          systemctl daemon-reload
          systemctl enable --now identidad-web.service
          systemctl enable --now httpd
      Tags:
        - { Key: Name, Value: 'Modulo13-DRS-Servidor-Origen' }
        - { Key: Practica, Value: 'DRS' }

Outputs:
  InstanceId:
    Value: !Ref ServidorOrigen
  PublicIp:
    Value: !GetAtt ServidorOrigen.PublicIp
  VpcId:
    Value: !Ref OrigenVpc
```

Fíjate en tres decisiones de la plantilla:

- **AMI con kernel 6.1 fijado.** El agente compila un driver de kernel durante la instalación y solo admite determinadas versiones de kernel; por eso el `UserData` instala `kernel-devel` de la versión exacta en ejecución.
- **`AWSElasticDisasterRecoveryEc2InstancePolicy` en el instance profile.** Con ella el agente se registra en DRS sin access keys.
- **`index.html` se regenera en cada arranque** con la región y el ID de instancia, leídos de IMDSv2. Así, al recuperar, sabrás a simple vista dónde estás.

Despliega:

```bash
aws cloudformation deploy \
  --template-file plantillas/modulo13-drs-origen.yaml \
  --stack-name "$STACK_ORIGEN" \
  --capabilities CAPABILITY_IAM \
  --region "$REGION_ORIGEN"

export INSTANCE_ID=$(salida "$STACK_ORIGEN" "$REGION_ORIGEN" InstanceId)
export ORIGEN_IP=$(salida "$STACK_ORIGEN" "$REGION_ORIGEN" PublicIp)
echo "Origen: $INSTANCE_ID ($ORIGEN_IP)"
```

Espera a que termine el `UserData` y comprueba la "aplicación":

```bash
until curl -sf --max-time 3 "http://$ORIGEN_IP" >/dev/null; do echo "Esperando a httpd..."; sleep 10; done
curl -s "http://$ORIGEN_IP"
curl -s "http://$ORIGEN_IP/pedidos.txt"
```

Debes ver `Region: eu-west-1` y el `Pedido 0001`.

## Paso 4: Despliega la red de recuperación (staging + recuperación)

Guarda como `plantillas/modulo13-drs-recuperacion.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Modulo 13 - Region de RECUPERACION: staging area de DRS y red donde se levantan las instancias recuperadas'

Parameters:
  OrigenCidr:
    Type: String
    Description: 'IP publica del servidor de origen en formato /32 (unico autorizado a replicar por TCP 1500)'
    AllowedPattern: '^(\d{1,3}\.){3}\d{1,3}/\d{1,2}$'

Resources:

  DrVpc:
    Type: 'AWS::EC2::VPC'
    Properties:
      CidrBlock: '10.131.0.0/16'
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - { Key: Name, Value: 'Modulo13-DRS-Recuperacion-VPC' }
        - { Key: Practica, Value: 'DRS' }

  InternetGateway:
    Type: 'AWS::EC2::InternetGateway'
    Properties:
      Tags:
        - { Key: Practica, Value: 'DRS' }

  AttachGateway:
    Type: 'AWS::EC2::VPCGatewayAttachment'
    Properties:
      VpcId: !Ref DrVpc
      InternetGatewayId: !Ref InternetGateway

  PublicRouteTable:
    Type: 'AWS::EC2::RouteTable'
    Properties:
      VpcId: !Ref DrVpc
      Tags:
        - { Key: Practica, Value: 'DRS' }

  PublicRoute:
    Type: 'AWS::EC2::Route'
    DependsOn: AttachGateway
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: '0.0.0.0/0'
      GatewayId: !Ref InternetGateway

  ## ----- Staging area: aqui viven los servidores de replicacion (EC2 baratas)
  ## y los volumenes EBS de staging + snapshots. Coste bajo y constante. -----
  SubnetStaging:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref DrVpc
      CidrBlock: '10.131.1.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']
      MapPublicIpOnLaunch: true
      Tags:
        - { Key: Name, Value: 'Modulo13-DRS-Staging' }
        - { Key: Practica, Value: 'DRS' }

  SubnetStagingRTAssoc:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref SubnetStaging
      RouteTableId: !Ref PublicRouteTable

  ## ----- Subred de recuperacion: aqui DRS lanza las instancias de drill/failover -----
  SubnetRecuperacion:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref DrVpc
      CidrBlock: '10.131.2.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']
      MapPublicIpOnLaunch: true
      Tags:
        - { Key: Name, Value: 'Modulo13-DRS-Recuperacion' }
        - { Key: Practica, Value: 'DRS' }

  SubnetRecuperacionRTAssoc:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref SubnetRecuperacion
      RouteTableId: !Ref PublicRouteTable

  ## Security group PROPIO para los servidores de replicacion.
  ## Usamos este en vez del SG por defecto de DRS (associateDefaultSecurityGroup=false)
  ## para que no quede un SG huerfano que bloquee el borrado de la VPC.
  ReplicacionSecurityGroup:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: 'Servidores de replicacion DRS - TCP 1500 solo desde el origen'
      VpcId: !Ref DrVpc
      SecurityGroupIngress:
        - { IpProtocol: 'tcp', FromPort: 1500, ToPort: 1500, CidrIp: !Ref OrigenCidr }
      Tags:
        - { Key: Name, Value: 'Modulo13-DRS-Replicacion-SG' }
        - { Key: Practica, Value: 'DRS' }

  RecuperacionSecurityGroup:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: 'Instancias recuperadas - HTTP publico para validar el servicio'
      VpcId: !Ref DrVpc
      SecurityGroupIngress:
        - { IpProtocol: 'tcp', FromPort: 80, ToPort: 80, CidrIp: '0.0.0.0/0' }
      Tags:
        - { Key: Name, Value: 'Modulo13-DRS-Recuperacion-SG' }
        - { Key: Practica, Value: 'DRS' }

Outputs:
  VpcId:
    Value: !Ref DrVpc
  SubnetStagingId:
    Value: !Ref SubnetStaging
  SubnetRecuperacionId:
    Value: !Ref SubnetRecuperacion
  ReplicacionSgId:
    Value: !GetAtt ReplicacionSecurityGroup.GroupId
  RecuperacionSgId:
    Value: !GetAtt RecuperacionSecurityGroup.GroupId
```

El security group de los servidores de replicación solo acepta TCP 1500 desde la IP pública del origen. Pásala como parámetro:

```bash
aws cloudformation deploy \
  --template-file plantillas/modulo13-drs-recuperacion.yaml \
  --stack-name "$STACK_DR" \
  --parameter-overrides OrigenCidr="${ORIGEN_IP}/32" \
  --region "$REGION_DR"

export SUBNET_STAGING=$(salida "$STACK_DR" "$REGION_DR" SubnetStagingId)
export SUBNET_RECUP=$(salida "$STACK_DR" "$REGION_DR" SubnetRecuperacionId)
export SG_REPLICACION=$(salida "$STACK_DR" "$REGION_DR" ReplicacionSgId)
export SG_RECUP=$(salida "$STACK_DR" "$REGION_DR" RecuperacionSgId)
echo "Staging: $SUBNET_STAGING | Recuperacion: $SUBNET_RECUP | SG repl: $SG_REPLICACION | SG recup: $SG_RECUP"
```

## Paso 5: Plantillas de replicación y de lanzamiento de DRS

DRS usa dos plantillas por región que heredan todos los source servers nuevos:

- **Plantilla de replicación:** dónde va el staging, qué tipo de servidor de replicación, cifrado y política de snapshots PIT.
- **Plantilla de lanzamiento:** cómo se lanza la instancia recuperada (arrancada o parada, *right-sizing*, si copia IP privada o etiquetas).

### 5.1 Plantilla de replicación

```bash
cat > replicacion-plantilla.json <<EOF
{
  "stagingAreaSubnetId": "${SUBNET_STAGING}",
  "associateDefaultSecurityGroup": false,
  "replicationServersSecurityGroupsIDs": ["${SG_REPLICACION}"],
  "replicationServerInstanceType": "t3.small",
  "useDedicatedReplicationServer": false,
  "defaultLargeStagingDiskType": "GP3",
  "ebsEncryption": "DEFAULT",
  "bandwidthThrottling": 0,
  "dataPlaneRouting": "PUBLIC_IP",
  "createPublicIP": true,
  "autoReplicateNewDisks": true,
  "stagingAreaTags": { "Practica": "DRS" },
  "pitPolicy": [
    { "ruleID": 1, "units": "MINUTE", "interval": 10, "retentionDuration": 60, "enabled": true },
    { "ruleID": 2, "units": "HOUR",   "interval": 1,  "retentionDuration": 24, "enabled": true },
    { "ruleID": 3, "units": "DAY",    "interval": 1,  "retentionDuration": 1,  "enabled": true }
  ]
}
EOF
```

Claves de esta configuración:

- `associateDefaultSecurityGroup: false` + nuestro SG: DRS no crea su propio security group en la VPC, que luego bloquearía el borrado de la pila.
- `dataPlaneRouting: PUBLIC_IP` + `createPublicIP: true`: el origen está en otra región y llega al servidor de replicación por Internet. En producción usarías `PRIVATE_IP` sobre VPN, Direct Connect o peering.
- `stagingAreaTags`: DRS etiqueta con `Practica=DRS` todo lo que crea en el staging (EC2, EBS, snapshots). Lo aprovecharás en la limpieza.
- La retención diaria es de 1 día (por defecto son 7) para que la práctica no acumule snapshots.

Crea la plantilla, o actualízala si la región ya tenía una:

```bash
EXISTENTE=$(aws drs describe-replication-configuration-templates --region "$REGION_DR" \
  --query "items[0].replicationConfigurationTemplateID" --output text)

if [ "$EXISTENTE" == "None" ] || [ -z "$EXISTENTE" ]; then
  export REPL_TEMPLATE_ID=$(aws drs create-replication-configuration-template \
    --cli-input-json file://replicacion-plantilla.json \
    --tags Practica=DRS \
    --region "$REGION_DR" \
    --query "replicationConfigurationTemplateID" --output text)
else
  echo "AVISO: ya existia la plantilla $EXISTENTE; se actualiza (no la borres al final si no es tuya)."
  export REPL_TEMPLATE_ID=$EXISTENTE
  aws drs update-replication-configuration-template \
    --replication-configuration-template-id "$EXISTENTE" \
    --cli-input-json file://replicacion-plantilla.json \
    --region "$REGION_DR" >/dev/null
fi
echo "Plantilla de replicacion: $REPL_TEMPLATE_ID"
```

### 5.2 Plantilla de lanzamiento

```bash
EXISTENTE_LC=$(aws drs describe-launch-configuration-templates --region "$REGION_DR" \
  --query "items[0].launchConfigurationTemplateID" --output text)

if [ "$EXISTENTE_LC" == "None" ] || [ -z "$EXISTENTE_LC" ]; then
  export LAUNCH_TEMPLATE_CFG_ID=$(aws drs create-launch-configuration-template \
    --launch-disposition STARTED \
    --target-instance-type-right-sizing-method NONE \
    --no-copy-private-ip \
    --no-copy-tags \
    --licensing osByol=false \
    --tags Practica=DRS \
    --region "$REGION_DR" \
    --query "launchConfigurationTemplateID" --output text)
else
  export LAUNCH_TEMPLATE_CFG_ID=$EXISTENTE_LC
  aws drs update-launch-configuration-template \
    --launch-configuration-template-id "$EXISTENTE_LC" \
    --launch-disposition STARTED \
    --target-instance-type-right-sizing-method NONE \
    --no-copy-private-ip \
    --no-copy-tags \
    --region "$REGION_DR" >/dev/null
fi
echo "Plantilla de lanzamiento: $LAUNCH_TEMPLATE_CFG_ID"
```

- `STARTED`: la instancia recuperada arranca sola.
- `right-sizing NONE`: el tipo de instancia lo decides tú en el launch template de EC2 (Paso 9), no DRS.
- `no-copy-private-ip`: la VPC de recuperación usa otro CIDR, así que la IP privada del origen no existe allí.

## Paso 6: Comprueba que el origen está listo para el agente

Vas a instalar el agente por **SSM Run Command**, sin SSH. Comprueba que la instancia está registrada en SSM:

```bash
until [ "$(aws ssm describe-instance-information --region "$REGION_ORIGEN" \
  --filters "Key=InstanceIds,Values=$INSTANCE_ID" \
  --query "InstanceInformationList[0].PingStatus" --output text)" == "Online" ]; do
  echo "Esperando a que SSM vea la instancia..."; sleep 10
done
echo "SSM Online"
```

## Paso 7: Instala el AWS Replication Agent

Fíjate en dos detalles del comando:

- El instalador se descarga del bucket de la **región de destino** y se registra con `--region $REGION_DR`. Ahí es donde aparecerá el source server.
- `--no-prompt` replica todos los discos sin preguntar. No hacen falta credenciales porque el instance profile lleva `AWSElasticDisasterRecoveryEc2InstancePolicy`.

```bash
cat > instalar-agente.json <<EOF
{
  "commands": [
    "set -euo pipefail",
    "cd /root",
    "echo Kernel: \$(uname -r)",
    "rpm -q kernel-devel-\$(uname -r)",
    "curl -fsSL -o aws-replication-installer-init https://aws-elastic-disaster-recovery-${REGION_DR}.s3.${REGION_DR}.amazonaws.com/latest/linux/aws-replication-installer-init",
    "chmod +x aws-replication-installer-init",
    "./aws-replication-installer-init --region ${REGION_DR} --no-prompt",
    "systemctl is-active aws-replication-agent || true"
  ],
  "executionTimeout": ["1800"]
}
EOF

export CMD_ID=$(aws ssm send-command \
  --instance-ids "$INSTANCE_ID" \
  --document-name AWS-RunShellScript \
  --comment "Modulo13 - instalar agente DRS" \
  --parameters file://instalar-agente.json \
  --region "$REGION_ORIGEN" \
  --query "Command.CommandId" --output text)

while true; do
  ESTADO=$(aws ssm get-command-invocation --command-id "$CMD_ID" --instance-id "$INSTANCE_ID" \
    --region "$REGION_ORIGEN" --query "Status" --output text 2>/dev/null)
  echo "$(date +%H:%M:%S) - Instalacion del agente: $ESTADO"
  case "$ESTADO" in Success|Failed|Cancelled|TimedOut) break ;; esac
  sleep 15
done

aws ssm get-command-invocation --command-id "$CMD_ID" --instance-id "$INSTANCE_ID" \
  --region "$REGION_ORIGEN" --query "[StandardOutputContent, StandardErrorContent]" --output text | tail -25
```

Si falla en `rpm -q kernel-devel...`, el `UserData` no pudo instalar las cabeceras de kernel y el agente no compilará su driver. Revisa `/var/log/cloud-init-output.log` con *Session Manager*.

## Paso 8: Sigue la replicación hasta `CONTINUOUS`

El servidor ya aparece en DRS, en la región de **destino**:

```bash
export SOURCE_SERVER_ID=$(aws drs describe-source-servers --region "$REGION_DR" \
  --query "items[?sourceProperties.identificationHints.awsInstanceID=='${INSTANCE_ID}'].sourceServerID | [0]" \
  --output text)
echo "Source server: $SOURCE_SERVER_ID"
```

Mientras la sincronización inicial avanza, DRS lanza por su cuenta el servidor de replicación en la subred de staging:

```bash
aws ec2 describe-instances --region "$REGION_DR" \
  --filters "Name=tag:Practica,Values=DRS" "Name=instance-state-name,Values=pending,running" \
  --query "Reservations[].Instances[].[InstanceId, InstanceType, SubnetId, Tags[?Key=='Name']|[0].Value]" \
  --output table
```

Sigue el progreso:

```bash
FILTRO_SS="{\"sourceServerIDs\":[\"$SOURCE_SERVER_ID\"]}"
while true; do
  read -r ESTADO REPL TOTAL LAG <<< "$(aws drs describe-source-servers --region "$REGION_DR" \
    --filters "$FILTRO_SS" \
    --query "items[0].[dataReplicationInfo.dataReplicationState, dataReplicationInfo.replicatedDisks[0].replicatedStorageBytes, dataReplicationInfo.replicatedDisks[0].totalStorageBytes, dataReplicationInfo.lagDuration]" \
    --output text)"
  if [[ "$TOTAL" =~ ^[0-9]+$ && "$REPL" =~ ^[0-9]+$ && "$TOTAL" -gt 0 ]]; then PCT=$(( REPL * 100 / TOTAL )); else PCT=0; fi
  echo "$(date +%H:%M:%S) - Estado: $ESTADO | Replicado: ${PCT}% | Lag: $LAG"
  [ "$ESTADO" == "CONTINUOUS" ] && break
  sleep 30
done
```

Estados que verás pasar: `INITIATING` → `INITIAL_SYNC` → `CREATING_SNAPSHOT` → `CONTINUOUS`. Desde `CONTINUOUS`, cada escritura en el origen viaja al staging en segundos: ese es tu RPO.

> **Si cierras la terminal**, recupera las variables con el Paso 0 y luego:
> ```bash
> export INSTANCE_ID=$(salida "$STACK_ORIGEN" "$REGION_ORIGEN" InstanceId)
> export ORIGEN_IP=$(salida "$STACK_ORIGEN" "$REGION_ORIGEN" PublicIp)
> export SUBNET_RECUP=$(salida "$STACK_DR" "$REGION_DR" SubnetRecuperacionId)
> export SG_RECUP=$(salida "$STACK_DR" "$REGION_DR" RecuperacionSgId)
> export SOURCE_SERVER_ID=$(aws drs describe-source-servers --region "$REGION_DR" \
>   --query "items[?sourceProperties.identificationHints.awsInstanceID=='${INSTANCE_ID}'].sourceServerID | [0]" --output text)
> ```

## Paso 9: Configura dónde y cómo se lanzará la instancia recuperada

Por cada source server, DRS crea un **launch template de EC2** propio. La instancia recuperada se lanza con su **versión por defecto**. Vamos a crear una versión nueva que la coloque en la subred de recuperación con el SG que permite HTTP:

```bash
export LT_ID=$(aws drs get-launch-configuration --source-server-id "$SOURCE_SERVER_ID" \
  --region "$REGION_DR" --query "ec2LaunchTemplateID" --output text)
echo "Launch template de DRS: $LT_ID"

# Lo que DRS puso por defecto
aws ec2 describe-launch-template-versions --launch-template-id "$LT_ID" --versions '$Default' \
  --region "$REGION_DR" --query "LaunchTemplateVersions[0].LaunchTemplateData"

cat > lt-recuperacion.json <<EOF
{
  "InstanceType": "t3.small",
  "NetworkInterfaces": [
    {
      "DeviceIndex": 0,
      "SubnetId": "${SUBNET_RECUP}",
      "Groups": ["${SG_RECUP}"],
      "AssociatePublicIpAddress": true,
      "DeleteOnTermination": true
    }
  ],
  "TagSpecifications": [
    { "ResourceType": "instance", "Tags": [ { "Key": "Name", "Value": "Modulo13-DRS-Recuperada" }, { "Key": "Practica", "Value": "DRS" } ] },
    { "ResourceType": "volume",   "Tags": [ { "Key": "Practica", "Value": "DRS" } ] }
  ]
}
EOF

VERSION_DRS=$(aws ec2 describe-launch-templates --launch-template-ids "$LT_ID" \
  --region "$REGION_DR" --query "LaunchTemplates[0].DefaultVersionNumber" --output text)

NUEVA_VERSION=$(aws ec2 create-launch-template-version \
  --launch-template-id "$LT_ID" \
  --source-version "$VERSION_DRS" \
  --version-description "Modulo13 - subred y SG de recuperacion" \
  --launch-template-data file://lt-recuperacion.json \
  --region "$REGION_DR" \
  --query "LaunchTemplateVersion.VersionNumber" --output text)

aws ec2 modify-launch-template --launch-template-id "$LT_ID" \
  --default-version "$NUEVA_VERSION" --region "$REGION_DR" >/dev/null
echo "Version por defecto ahora: $NUEVA_VERSION"
```

> Si `create-launch-template-version` falla diciendo que no se pueden especificar security groups a nivel de instancia y de interfaz a la vez, la versión por defecto de DRS trae `SecurityGroupIds`. Repite el comando **sin** `--source-version` y añade al JSON `"IamInstanceProfile": {"Name": "AWSElasticDisasterRecoveryRecoveryInstanceRole"}`.

Revisa la configuración de lanzamiento completa que usará DRS:

```bash
aws drs get-launch-configuration --source-server-id "$SOURCE_SERVER_ID" --region "$REGION_DR"
```

## Paso 10: Genera "datos de negocio" en el origen

Escribe un pedido nuevo en el origen. Si después aparece en la instancia recuperada, demuestra que la replicación es continua y no una copia del momento del despliegue:

```bash
aws ssm send-command --instance-ids "$INSTANCE_ID" --document-name AWS-RunShellScript \
  --parameters '{"commands":["echo \"Pedido 0002 - $(date -u +%Y-%m-%dT%H:%M:%SZ) - antes del drill\" >> /var/www/html/pedidos.txt"]}' \
  --region "$REGION_ORIGEN" --query "Command.CommandId" --output text

sleep 5
curl -s "http://$ORIGEN_IP/pedidos.txt"
```

## Paso 11: Drill — recuperación de prueba sin tocar el origen

Lanza el drill y cronometra el RTO, desde la orden hasta que la web responde en París:

```bash
export T0=$(date +%s)
export JOB_ID=$(aws drs start-recovery --is-drill \
  --source-servers sourceServerID="$SOURCE_SERVER_ID" \
  --tags Practica=DRS \
  --region "$REGION_DR" \
  --query "job.jobID" --output text)
echo "Drill iniciado: $JOB_ID a las $(date +%H:%M:%S)"

FILTRO_JOB="{\"jobIDs\":[\"$JOB_ID\"]}"
while true; do
  read -r ESTADO LANZ <<< "$(aws drs describe-jobs --filters "$FILTRO_JOB" --region "$REGION_DR" \
    --query "items[0].[status, participatingServers[0].launchStatus]" --output text)"
  echo "$(date +%H:%M:%S) - Job: $ESTADO | Lanzamiento: $LANZ"
  [ "$ESTADO" == "COMPLETED" ] && break
  sleep 20
done
```

Revisa qué hizo DRS paso a paso (snapshot, conversión, lanzamiento):

```bash
aws drs describe-job-log-items --job-id "$JOB_ID" --region "$REGION_DR" \
  --query "items[].[logDateTime, event]" --output table
```

Localiza la instancia recuperada y espera a que sirva la web:

```bash
export RECOVERY_ID=$(aws drs describe-jobs --filters "$FILTRO_JOB" --region "$REGION_DR" \
  --query "items[0].participatingServers[0].recoveryInstanceID" --output text)

FILTRO_RI="{\"recoveryInstanceIDs\":[\"$RECOVERY_ID\"]}"
export EC2_RECUP=$(aws drs describe-recovery-instances --filters "$FILTRO_RI" --region "$REGION_DR" \
  --query "items[0].ec2InstanceID" --output text)
export IP_RECUP=$(aws ec2 describe-instances --instance-ids "$EC2_RECUP" --region "$REGION_DR" \
  --query "Reservations[0].Instances[0].PublicIpAddress" --output text)
echo "Instancia recuperada: $EC2_RECUP ($IP_RECUP)"

until curl -sf --max-time 3 "http://$IP_RECUP" >/dev/null; do echo "Esperando a la web recuperada..."; sleep 10; done
echo "RTO del drill: $(( $(date +%s) - T0 )) segundos"

curl -s "http://$IP_RECUP"
curl -s "http://$IP_RECUP/pedidos.txt"
```

Comprueba:

- `Region: eu-west-3` e `Instancia: i-...` distinta de la de origen. El servicio de systemd ha regenerado la página en el nuevo arranque.
- `pedidos.txt` contiene el **Pedido 0002**.

Calcula el RPO, es decir, el instante de los datos con los que se lanzó:

```bash
aws drs describe-recovery-instances --filters "$FILTRO_RI" --region "$REGION_DR" \
  --query "items[0].{Drill:isDrill, InstanteDatos:pointInTimeSnapshotDateTime, EC2:ec2InstanceID}"
```

Compara `InstanteDatos` con la hora del Pedido 0002: la diferencia es tu RPO.

Y lo más importante de un drill: **el origen sigue intacto y replicando**:

```bash
curl -s "http://$ORIGEN_IP" | grep Region
aws drs describe-source-servers --filters "$FILTRO_SS" --region "$REGION_DR" \
  --query "items[0].dataReplicationInfo.dataReplicationState" --output text
```

## Paso 12: Termina la instancia del drill

```bash
TERM_JOB=$(aws drs terminate-recovery-instances --recovery-instance-ids "$RECOVERY_ID" \
  --region "$REGION_DR" --query "job.jobID" --output text)

FILTRO_TJ="{\"jobIDs\":[\"$TERM_JOB\"]}"
until [ "$(aws drs describe-jobs --filters "$FILTRO_TJ" --region "$REGION_DR" \
  --query "items[0].status" --output text)" == "COMPLETED" ]; do
  echo "Terminando instancia del drill..."; sleep 15
done
aws ec2 wait instance-terminated --instance-ids "$EC2_RECUP" --region "$REGION_DR"
echo "Drill limpio"
```

## Paso 13: El desastre — failover real

### 13.1 Último pedido antes del desastre

```bash
aws ssm send-command --instance-ids "$INSTANCE_ID" --document-name AWS-RunShellScript \
  --parameters '{"commands":["echo \"Pedido 0003 - $(date -u +%Y-%m-%dT%H:%M:%SZ) - ultimo antes del desastre\" >> /var/www/html/pedidos.txt"]}' \
  --region "$REGION_ORIGEN" --query "Command.CommandId" --output text

sleep 30
curl -s "http://$ORIGEN_IP/pedidos.txt"
aws drs describe-source-servers --filters "$FILTRO_SS" --region "$REGION_DR" \
  --query "items[0].dataReplicationInfo.[dataReplicationState, lagDuration]" --output text
```

### 13.2 Simula la caída de la región de origen

```bash
aws ec2 stop-instances --instance-ids "$INSTANCE_ID" --region "$REGION_ORIGEN" >/dev/null
aws ec2 wait instance-stopped --instance-ids "$INSTANCE_ID" --region "$REGION_ORIGEN"
echo "DESASTRE a las $(date +%H:%M:%S)"
curl -s --max-time 5 "http://$ORIGEN_IP" || echo "El origen ya no responde"
```

### 13.3 Failover

Es el mismo comando que el drill, pero con `--no-is-drill`. Sin `recoverySnapshotID`, DRS usa los datos más recientes que llegaron al staging:

```bash
export T0=$(date +%s)
export JOB_ID=$(aws drs start-recovery --no-is-drill \
  --source-servers sourceServerID="$SOURCE_SERVER_ID" \
  --tags Practica=DRS \
  --region "$REGION_DR" \
  --query "job.jobID" --output text)

FILTRO_JOB="{\"jobIDs\":[\"$JOB_ID\"]}"
until [ "$(aws drs describe-jobs --filters "$FILTRO_JOB" --region "$REGION_DR" \
  --query "items[0].status" --output text)" == "COMPLETED" ]; do
  echo "$(date +%H:%M:%S) - Failover en curso..."; sleep 20
done

export RECOVERY_ID=$(aws drs describe-jobs --filters "$FILTRO_JOB" --region "$REGION_DR" \
  --query "items[0].participatingServers[0].recoveryInstanceID" --output text)
FILTRO_RI="{\"recoveryInstanceIDs\":[\"$RECOVERY_ID\"]}"
export EC2_RECUP=$(aws drs describe-recovery-instances --filters "$FILTRO_RI" --region "$REGION_DR" \
  --query "items[0].ec2InstanceID" --output text)
export IP_RECUP=$(aws ec2 describe-instances --instance-ids "$EC2_RECUP" --region "$REGION_DR" \
  --query "Reservations[0].Instances[0].PublicIpAddress" --output text)

until curl -sf --max-time 3 "http://$IP_RECUP" >/dev/null; do sleep 10; done
echo "RTO del failover: $(( $(date +%s) - T0 )) segundos"

curl -s "http://$IP_RECUP"
curl -s "http://$IP_RECUP/pedidos.txt"
```

El **Pedido 0003**, escrito segundos antes de "perder" la región, está en París. En un caso real, ahora cambiarías el DNS (por ejemplo, un registro de Route 53 con *failover routing*) para apuntar a la nueva instancia.

## Paso 14: ¿Y el failback?

Cuando la región de origen vuelve, el camino de regreso es simétrico:

1. `aws drs reverse-replication --recovery-instance-id <id>` invierte el sentido: la instancia de París pasa a ser origen y replica hacia Irlanda.
2. Cuando esa replicación inversa está en `CONTINUOUS`, lanzas un drill o una recuperación **en Irlanda**.
3. Validas, mueves el DNS de vuelta y vuelves a proteger el servidor de Irlanda hacia París.

No lo ejecutamos en la práctica porque duplica la infraestructura de staging (ahora en `eu-west-1`) y el tiempo de sincronización. Conviene que lo tengas presente: **un plan de DR sin failback probado está a medias**.

## Paso 15: Limpieza — eliminar TODOS los recursos

Hay que borrar en un orden concreto, porque DRS crea recursos que CloudFormation no conoce y que bloquean el borrado de las pilas:

| Orden | Qué | Por qué en ese orden |
|---|---|---|
| 1 | Instancias recuperadas | No se puede desconectar un source server que tenga *recovery instances* |
| 2 | Source server (desconectar + borrar) | Detiene la replicación y la facturación de DRS |
| 3 | Servidores de replicación/conversión | DRS los borra "en un máximo de 90 minutos"; los terminamos ya |
| 4 | Volúmenes y snapshots de staging | Los ha creado DRS, no CloudFormation |
| 5 | Launch template de EC2 de DRS | Igual |
| 6 | Plantillas de replicación y lanzamiento de DRS | Configuración por región |
| 7 | Pilas de recuperación y de origen | Las VPC ya no tienen dependencias |
| 8 | Instance profiles, roles y rol vinculado | Los instance profiles los creó `initialize-service` |
| 9 | Ficheros locales y verificación final | |

> Atajo: `scripts/limpieza-total.sh` ejecuta exactamente estos pasos de forma idempotente (puedes relanzarlo si algo falla a medias). Aquí los tienes desglosados para que entiendas cada uno.

Si cerraste la terminal, carga el Paso 0 y recupera `INSTANCE_ID` como en el Paso 8.

### 15.1 Termina todas las instancias recuperadas

```bash
RIS=$(aws drs describe-recovery-instances --region "$REGION_DR" \
  --query "items[].recoveryInstanceID" --output text)
if [ -n "$RIS" ]; then
  aws drs terminate-recovery-instances --recovery-instance-ids $RIS --region "$REGION_DR" >/dev/null
  until [ -z "$(aws drs describe-recovery-instances --region "$REGION_DR" \
    --query "items[].recoveryInstanceID" --output text)" ]; do
    echo "Esperando a que DRS termine las instancias recuperadas..."; sleep 20
  done
fi
echo "Sin recovery instances"
```

### 15.2 Desconecta y borra el source server

```bash
for SS in $(aws drs describe-source-servers --region "$REGION_DR" \
  --query "items[?sourceProperties.identificationHints.awsInstanceID=='${INSTANCE_ID}'].sourceServerID" \
  --output text); do
  echo "Desconectando $SS"
  aws drs disconnect-source-server --source-server-id "$SS" --region "$REGION_DR" >/dev/null || true
  until [ "$(aws drs describe-source-servers --filters "{\"sourceServerIDs\":[\"$SS\"]}" --region "$REGION_DR" \
    --query "items[0].dataReplicationInfo.dataReplicationState" --output text)" == "DISCONNECTED" ]; do
    sleep 10
  done
  aws drs delete-source-server --source-server-id "$SS" --region "$REGION_DR"
  echo "Borrado $SS"
done
```

### 15.3 Termina los servidores de replicación y conversión

Tras la desconexión, DRS ya no los necesita. No esperes hasta 90 minutos:

```bash
IDS=$(aws ec2 describe-instances --region "$REGION_DR" \
  --filters "Name=tag:Practica,Values=DRS" "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query "Reservations[].Instances[].InstanceId" --output text)
IDS_DRS=$(aws ec2 describe-instances --region "$REGION_DR" \
  --filters "Name=tag-key,Values=AWSElasticDisasterRecoveryManaged" "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query "Reservations[].Instances[].InstanceId" --output text)
TODAS=$(echo $IDS $IDS_DRS | tr ' ' '\n' | sort -u | tr '\n' ' ')

if [ -n "${TODAS// /}" ]; then
  echo "Terminando: $TODAS"
  aws ec2 terminate-instances --instance-ids $TODAS --region "$REGION_DR" >/dev/null
  aws ec2 wait instance-terminated --instance-ids $TODAS --region "$REGION_DR"
fi
echo "Sin EC2 de staging"
```

### 15.4 Borra volúmenes y snapshots de staging

```bash
for FILTRO in "Name=tag:Practica,Values=DRS" "Name=tag-key,Values=AWSElasticDisasterRecoveryManaged"; do
  for V in $(aws ec2 describe-volumes --region "$REGION_DR" --filters "$FILTRO" "Name=status,Values=available" \
    --query "Volumes[].VolumeId" --output text); do
    echo "Borrando volumen $V"; aws ec2 delete-volume --volume-id "$V" --region "$REGION_DR"
  done
  for S in $(aws ec2 describe-snapshots --owner-ids self --region "$REGION_DR" --filters "$FILTRO" \
    --query "Snapshots[].SnapshotId" --output text); do
    echo "Borrando snapshot $S"; aws ec2 delete-snapshot --snapshot-id "$S" --region "$REGION_DR"
  done
done
```

### 15.5 Borra el launch template de EC2 que creó DRS

```bash
LTS=$(aws ec2 describe-launch-templates --region "$REGION_DR" \
  --filters "Name=tag-key,Values=AWSElasticDisasterRecoveryManaged" \
  --query "LaunchTemplates[].LaunchTemplateId" --output text)
for L in ${LT_ID:-} $LTS; do
  aws ec2 delete-launch-template --launch-template-id "$L" --region "$REGION_DR" >/dev/null 2>&1 \
    && echo "Borrado launch template $L"
done
```

### 15.6 Borra las plantillas de DRS en ambas regiones

> Sáltate este paso si las plantillas ya existían antes de la práctica (aviso del Paso 5).

```bash
for R in "$REGION_DR" "$REGION_ORIGEN"; do
  for T in $(aws drs describe-replication-configuration-templates --region "$R" \
    --query "items[].replicationConfigurationTemplateID" --output text); do
    aws drs delete-replication-configuration-template --replication-configuration-template-id "$T" --region "$R"
    echo "[$R] Borrada plantilla de replicacion $T"
  done
  for T in $(aws drs describe-launch-configuration-templates --region "$R" \
    --query "items[].launchConfigurationTemplateID" --output text); do
    aws drs delete-launch-configuration-template --launch-configuration-template-id "$T" --region "$R"
    echo "[$R] Borrada plantilla de lanzamiento $T"
  done
done
```

### 15.7 Borra las pilas de recuperación y de origen

Antes de borrar la pila de recuperación, comprueba que no queda en la VPC ningún security group ni ENI que no sea de CloudFormation:

```bash
VPC_DR=$(salida "$STACK_DR" "$REGION_DR" VpcId)
SGS_PILA=$(aws cloudformation describe-stack-resources --stack-name "$STACK_DR" --region "$REGION_DR" \
  --query "StackResources[?ResourceType=='AWS::EC2::SecurityGroup'].PhysicalResourceId" --output text)

for ENI in $(aws ec2 describe-network-interfaces --region "$REGION_DR" \
  --filters "Name=vpc-id,Values=$VPC_DR" "Name=status,Values=available" \
  --query "NetworkInterfaces[].NetworkInterfaceId" --output text); do
  echo "Borrando ENI huerfana $ENI"; aws ec2 delete-network-interface --network-interface-id "$ENI" --region "$REGION_DR"
done

for SG in $(aws ec2 describe-security-groups --region "$REGION_DR" --filters "Name=vpc-id,Values=$VPC_DR" \
  --query "SecurityGroups[?GroupName!='default'].GroupId" --output text); do
  case " $SGS_PILA " in *" $SG "*) ;; *) echo "Borrando SG huerfano $SG"
    aws ec2 delete-security-group --group-id "$SG" --region "$REGION_DR" ;; esac
done

aws cloudformation delete-stack --stack-name "$STACK_DR" --region "$REGION_DR"
aws cloudformation delete-stack --stack-name "$STACK_ORIGEN" --region "$REGION_ORIGEN"
aws cloudformation wait stack-delete-complete --stack-name "$STACK_DR" --region "$REGION_DR"
aws cloudformation wait stack-delete-complete --stack-name "$STACK_ORIGEN" --region "$REGION_ORIGEN"
echo "Pilas de red y origen borradas"
```

### 15.8 IAM: instance profiles, roles y rol vinculado al servicio

> **Solo si desplegaste tú la pila `Modulo13-DRS-Roles` en el Paso 1.** Si los roles ya existían, otra persona o carga de trabajo está usando DRS en la cuenta: no los toques.

`initialize-service` metió cada rol de EC2 en un instance profile. Mientras sigan ahí, CloudFormation no puede borrar los roles (`DeleteConflict`):

```bash
if aws cloudformation describe-stacks --stack-name "$STACK_ROLES" --region "$REGION_DR" >/dev/null 2>&1; then

  for ROL in AWSElasticDisasterRecoveryReplicationServerRole AWSElasticDisasterRecoveryConversionServerRole \
             AWSElasticDisasterRecoveryRecoveryInstanceRole AWSElasticDisasterRecoveryRecoveryInstanceWithLaunchActionsRole \
             AWSElasticDisasterRecoveryAgentRole AWSElasticDisasterRecoveryFailbackRole; do
    for IP in $(aws iam list-instance-profiles-for-role --role-name "$ROL" \
      --query "InstanceProfiles[].InstanceProfileName" --output text 2>/dev/null); do
      aws iam remove-role-from-instance-profile --instance-profile-name "$IP" --role-name "$ROL"
      aws iam delete-instance-profile --instance-profile-name "$IP"
      echo "Borrado instance profile $IP"
    done
  done

  aws cloudformation delete-stack --stack-name "$STACK_ROLES" --region "$REGION_DR"
  aws cloudformation wait stack-delete-complete --stack-name "$STACK_ROLES" --region "$REGION_DR"
  echo "Roles de DRS borrados"

  TASK=$(aws iam delete-service-linked-role --role-name AWSServiceRoleForElasticDisasterRecovery \
    --query "DeletionTaskId" --output text)
  until ESTADO=$(aws iam get-service-linked-role-deletion-status --deletion-task-id "$TASK" \
    --query "Status" --output text) && [ "$ESTADO" != "IN_PROGRESS" ] && [ "$ESTADO" != "NOT_STARTED" ]; do
    sleep 5
  done
  echo "Rol vinculado al servicio: $ESTADO"
else
  echo "La pila de roles no es tuya: se conservan roles e instance profiles de DRS"
fi
```

Si el rol vinculado acaba en `FAILED`, todavía queda algún recurso de DRS en alguna región. Vuelve a 15.1–15.6 en ambas regiones.

### 15.9 Ficheros locales y verificación final

```bash
rm -f replicacion-plantilla.json instalar-agente.json lt-recuperacion.json

for R in "$REGION_DR" "$REGION_ORIGEN"; do
  echo "===== $R ====="
  echo "Source servers:      $(aws drs describe-source-servers --region "$R" --query 'length(items)' --output text)"
  echo "Recovery instances:  $(aws drs describe-recovery-instances --region "$R" --query 'length(items)' --output text)"
  echo "Plantillas repl.:    $(aws drs describe-replication-configuration-templates --region "$R" --query 'length(items)' --output text)"
  echo "Plantillas lanz.:    $(aws drs describe-launch-configuration-templates --region "$R" --query 'length(items)' --output text)"
  echo "EC2 Practica=DRS:    $(aws ec2 describe-instances --region "$R" --filters Name=tag:Practica,Values=DRS Name=instance-state-name,Values=pending,running,stopping,stopped --query 'length(Reservations[].Instances[])' --output text)"
  echo "EBS Practica=DRS:    $(aws ec2 describe-volumes --region "$R" --filters Name=tag:Practica,Values=DRS --query 'length(Volumes)' --output text)"
  echo "Snapshots DRS:       $(aws ec2 describe-snapshots --owner-ids self --region "$R" --filters Name=tag:Practica,Values=DRS --query 'length(Snapshots)' --output text)"
  echo "Pilas Modulo13-DRS:  $(aws cloudformation list-stacks --region "$R" --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE DELETE_FAILED ROLLBACK_COMPLETE --query "length(StackSummaries[?starts_with(StackName,'Modulo13-DRS')])" --output text)"
done
echo "Roles IAM de DRS:    $(aws iam list-roles --query "length(Roles[?starts_with(RoleName,'AWSElasticDisasterRecovery') || RoleName=='AWSServiceRoleForElasticDisasterRecovery'])" --output text)"
```