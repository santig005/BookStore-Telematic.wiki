## Objetivo 2: Escalamiento del Monolito en Nube AWS

### Configuración AWS para Escalamiento:

* Creamos una instancia de base de datos MySQL en AWS RDS.
* Configuramos el Security Group de la base de datos para permitir conexiones desde nuestras instancias EC2.
* Modificamos el archivo `docker-compose.yml` para conectar nuestra aplicación con la base de datos RDS.

### Creación de AMI para Auto Scaling:

* Lanzamos una nueva instancia EC2 y realizamos las instalaciones necesarias (Docker, Docker Compose).
* Configuramos nuestra aplicación para usar la base de datos RDS.
* Creamos una AMI (Amazon Machine Image) desde esta instancia para futuras instancias autoescaladas.

### Configuración de Auto Scaling Group (ASG):

* Creamos un Launch Template usando la AMI previamente creada.
* Configuramos el Auto Scaling Group para mantener al menos dos instancias EC2 activas, garantizando alta disponibilidad.

### Configuración del Application Load Balancer (ALB):

* Creamos un Target Group que dirige el tráfico hacia nuestras instancias EC2.
* Configuramos un Application Load Balancer (ALB) con un certificado SSL gestionado mediante AWS Certificate Manager (ACM).
* Asociamos el Auto Scaling Group con el Target Group del ALB.
* Actualizamos el DNS para apuntar hacia nuestro ALB.

### Pruebas y Validaciones del Escalamiento:

* Validamos el acceso a la aplicación escalada utilizando nuestro dominio(https://www.grwmdtmfsvjyy.store/) y SSL.
* Realizamos pruebas de carga y verificamos el correcto funcionamiento del escalado y la alta disponibilidad.

---
