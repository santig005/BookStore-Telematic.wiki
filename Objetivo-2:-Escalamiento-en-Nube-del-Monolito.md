En esta etapa, buscamos transformar nuestra arquitectura inicial en una solución más robusta y tolerante a fallos. Para ello, implementamos mecanismos de escalamiento horizontal, aprovechando servicios clave de AWS como RDS, ALB y Auto Scaling Groups. Este objetivo nos permitió garantizar alta disponibilidad, así como preparar la infraestructura para responder automáticamente ante incrementos en la demanda.

### Configuración AWS para Escalamiento:

* Creamos una instancia de base de datos MySQL en AWS RDS, lo cual nos permitió separar la lógica de la aplicación del almacenamiento de datos. Esta separación mejora la resiliencia del sistema y facilita tareas como respaldos automáticos y replicación.
* Configuramos el Security Group de la base de datos para que solo nuestras instancias EC2 autorizadas pudieran acceder al puerto 3306, manteniendo así un entorno seguro.
* Actualizamos el archivo `docker-compose.yml` para eliminar el contenedor de MySQL y apuntar directamente al endpoint proporcionado por RDS.

### Creación de AMI para Auto Scaling:

* Lanzamos una nueva instancia EC2 basada en Ubuntu, sobre la cual replicamos el entorno de ejecución del monolito.
* Instalamos Docker, Docker Compose y configuramos la conexión a RDS.
* Probamos el funcionamiento local y, una vez verificado, creamos una imagen AMI que serviría como base para escalar automáticamente en el futuro.

### Configuración de Auto Scaling Group (ASG):

* Creamos un Launch Template a partir de la AMI generada y lo utilizamos para definir las instancias que formarían parte del ASG.
* Establecimos un mínimo de 2 instancias y un máximo de 4, configurando reglas de escalamiento con base en el uso promedio de CPU.

### Configuración del Application Load Balancer (ALB):

* Implementamos un ALB que se encargó de distribuir el tráfico entre las distintas instancias activas.
* Vinculamos un certificado SSL mediante AWS Certificate Manager para garantizar la seguridad de las conexiones.
* Apuntamos nuestro dominio al DNS del ALB para que los usuarios siempre llegaran a una instancia saludable.

## Diagrama de despliegue:

A continuación, presentaremos el diagrama técnico de despliegue:
![image](https://github.com/user-attachments/assets/c0526325-aa88-4331-a7ae-27ea5a09e3b4)

### Pruebas y Validaciones del Escalamiento:

* Simulamos picos de carga para verificar que el escalamiento automático respondiera adecuadamente.
* Apagamos instancias manualmente y observamos cómo el sistema mantenía la disponibilidad redireccionando el tráfico a instancias activas.