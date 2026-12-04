# Examen Final – Cloud Computing

Infraestructura como Código en AWS con **CloudFormation** y **GitHub Actions**.
Empresa del escenario: *CloudComputing Electiva S.A.*

## Estructura del repositorio

```
.github/workflows/
├── deploy.yml        # Integrante 1 – crea los 6 stacks en orden
└── destroy.yml       # Integrante 2 – elimina los 6 stacks en orden inverso
templates/
├── s3.yml            # Stack 1 – Integrante 1
├── iam.yml           # Stack 2 – Integrante 1
├── security.yml      # Stack 3 – Integrante 1
├── ec2.yml           # Stack 4 – Integrante 2
├── alb-asg.yml       # Stack 5 – Integrante 2
└── automation.yml    # Stack 6 – Integrante 2
base-companero/
└── ec2.yml           # Borrador del Stack 4 para el Integrante 2 (moverlo a templates/)
app/                  # Aplicación web que se empaqueta en .zip y se sube a S3
README.md
```

## Reparto del trabajo

| | Integrante 1 | Integrante 2 |
|---|---|---|
| Stacks | 1. S3 · 2. IAM · 3. Security Groups | 4. EC2 estática · 5. ALB + ASG · 6. Automation |
| Workflow | `deploy.yml` | `destroy.yml` |
| Extra | Repositorio, ramas, protección y secretos | Diagrama en Lucidchart |

El Integrante 1 construye la base (no depende de nadie). El Integrante 2 consume sus
recursos mediante los **Exports** de la tabla de abajo.

`deploy.yml` **omite automáticamente** los stacks 4, 5 y 6 mientras sus plantillas no
existan en `templates/`, así que puede ejecutarse con solo la parte del Integrante 1.

### Pendiente para el Integrante 2

1. Mover `base-companero/ec2.yml` a `templates/ec2.yml` (ya usa `<Prefijo>-InstanceProfile`,
   `<Prefijo>-EC2-SG` y `<Prefijo>-BucketName`), revisarlo y subirlo en `feature/ec2`.
2. Crear `templates/alb-asg.yml`: Target Group, ALB, Launch Template (versión 2), ASG y
   Warm Pool. Debe exportar `ASGName`, `LaunchTemplateId` y `ALB-DNS`.
3. Crear `templates/automation.yml`: acciones programadas del ASG (usar `<Prefijo>-ASGName`).
4. Crear `.github/workflows/destroy.yml` (ver notas abajo).
5. Diagrama de arquitectura en Lucidchart.

## Nomenclatura

Todos los recursos usan el prefijo `Nombre-Apellido` (variable `PREFIJO` del workflow).
Nombres de los stacks:

| Orden | Stack | Plantilla |
|---|---|---|
| 1 | `S3-<Prefijo>` | `s3.yml` |
| 2 | `IAM-<Prefijo>` | `iam.yml` |
| 3 | `SecurityGroups-<Prefijo>` | `security.yml` |
| 4 | `EC2-<Prefijo>` | `ec2.yml` |
| 5 | `ALB-ASG-<Prefijo>` | `alb-asg.yml` |
| 6 | `Automation-<Prefijo>` | `automation.yml` |

## Contrato entre stacks (Exports)

Los stacks se comunican con `!ImportValue`. **Respetar exactamente estos nombres.**

| Stack | Export | Valor |
|---|---|---|
| S3 | `<Prefijo>-BucketName` | Nombre del bucket |
| S3 | `<Prefijo>-BucketArn` | ARN del bucket |
| IAM | `<Prefijo>-InstanceProfile` | Nombre del Instance Profile (usar en el Launch Template) |
| IAM | `<Prefijo>-RoleArn` | ARN del rol de las EC2 |
| Security | `<Prefijo>-EC2-SG` | SG de la EC2 pública (HTTP 80 desde 0.0.0.0/0) |
| Security | `<Prefijo>-ALB-SG` | SG del ALB (HTTP 80 desde 0.0.0.0/0) |
| Security | `<Prefijo>-App-SG` | SG de las instancias del ASG (HTTP 80 solo desde el ALB-SG) |
| ALB-ASG | `<Prefijo>-ASGName` | Nombre del Auto Scaling Group |
| ALB-ASG | `<Prefijo>-LaunchTemplateId` | ID del Launch Template |
| ALB-ASG | `<Prefijo>-ALB-DNS` | DNS público del ALB |

### Parámetros que envía `deploy.yml`

| Plantilla | Parámetros |
|---|---|
| `s3.yml` | `Prefijo`, `PrefijoMinusculas` |
| `iam.yml` | `Prefijo` |
| `security.yml` | `Prefijo`, `VpcId` (`AWS::EC2::VPC::Id`) |
| `ec2.yml` | `Prefijo`, `SubnetId` |
| `alb-asg.yml` | `Prefijo`, `VpcId`, `SubnetIds` (`List<AWS::EC2::Subnet::Id>`) |
| `automation.yml` | `Prefijo` |

Se usa la **VPC por defecto** de la cuenta (con sus subredes públicas en varias AZ).

## Notas para `destroy.yml`

- Eliminar en orden inverso: Automation → ALB-ASG → EC2 → SecurityGroups → IAM → S3.
- **Antes de borrar el stack S3, vaciar el bucket**
  (`aws s3 rm s3://<bucket> --recursive`); CloudFormation no elimina buckets con objetos.
- Usar `aws cloudformation wait stack-delete-complete` entre cada eliminación.

## GitFlow

- `main`: solo recibe merges desde `develop`; es la única rama que despliega en AWS.
- `develop`: rama de integración.
- `feature/*`: una rama por stack o workflow; se integran a `develop` mediante Pull Request
  aprobado por el otro integrante.

## Secretos requeridos (Settings → Environments → `production`)

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
