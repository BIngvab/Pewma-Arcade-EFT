# Pewma Arcade - EFT Soluciones Cloud

## Información del proyecto

- Estudiante: Fabián Domínguez
- Asignatura: CCY0010 - Soluciones Cloud
- Institución: Duoc UC
- Proyecto: Pewma Arcade - Juego 2048
- Región AWS: us-east-1
- Prefijo de recursos AWS: pewma-fd-

## Descripción

Implementación del juego 2048 mediante una arquitectura
en Amazon Web Services, orientada a la alta disponibilidad,
escalabilidad, seguridad y recuperación automática.

## Servicios utilizados

- Amazon VPC
- Amazon EC2
- Amazon EBS
- Amazon RDS for PostgreSQL Multi-AZ
- Amazon S3
- Application Load Balancer
- Amazon EC2 Auto Scaling
- AWS Secrets Manager
- Amazon CloudWatch
- AWS IAM

## Arquitectura

![Arquitectura AWS](Pewma_Arcade_Arquitectura.png)

## Archivos del repositorio

- user-data.sh: Script de inicialización de las instancias EC2.
- Pewma_Arcade_Arquitectura.drawio: Diagrama editable.
- Pewma_Arcade_Arquitectura.png: Diagrama de arquitectura.

## Configuración principal

- Dos zonas de disponibilidad.
- Dos subredes públicas y dos privadas.
- Instancias EC2 t3.micro.
- Auto Scaling con un mínimo de 2 y un máximo de 4 instancias.
- Política de escalado con objetivo de CPU del 50%.
- Base de datos PostgreSQL Multi-AZ en subredes privadas.
- Bucket S3 privado con versionado habilitado.
- Credenciales administradas mediante AWS Secrets Manager.

## Pruebas realizadas

- Distribución de tráfico entre instancias.
- Recuperación automática tras la terminación de una instancia.
- Persistencia del registro de servidores en PostgreSQL.

## Propuesta de mejora

Incorporación de Amazon CloudFront como CDN para mejorar
la distribución del contenido y reducir la latencia.

CloudFront corresponde a una propuesta y no a un servicio
implementado durante esta evaluación.

## Consideraciones de seguridad

Debido a que este repositorio es público, el archivo `user-data.sh` contiene una versión del script de arranque en la que se sustituyeron el ARN de AWS Secrets Manager y el endpoint de Amazon RDS por marcadores de configuración.

Esta modificación se realizó únicamente para evitar la exposición innecesaria de información de la infraestructura. La lógica del script se mantiene sin cambios y la contraseña de PostgreSQL continúa obteniéndose mediante AWS Secrets Manager.

Para ejecutar el script, se deben reemplazar estos marcadores por los valores correspondientes al entorno de AWS.