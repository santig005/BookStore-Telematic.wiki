### Ejemplo de Configuración Inicial para tu README.md

## Configuración Inicial

Esta sección describe los pasos para preparar el entorno de desarrollo y producción antes de desplegar la aplicación BookStore.

### Requisitos Previos
Asegúrate de tener instaladas las siguientes herramientas:
- **Python 3.9+**: Para ejecutar la aplicación Flask.
- **Docker**: Para los contenedores de la aplicación y la base de datos.
- **Docker Compose**: Para gestionar los servicios.
- **Git**: Para clonar el repositorio.
- **AWS CLI** (opcional): Si usas Amazon RDS o EKS, configura las credenciales de AWS.

### 1) Abrir el Repositorio de bookstore en visual estudio code
1. Descargar el archivo .zip
2. Descomprimir el archivo
Extrae el contenido del archivo .zip en tu sistema:
En Windows/Mac: Haz clic derecho sobre el archivo y selecciona "Extraer todo" o usa una herramienta como WinRAR/7-Zip.
En Linux: Usa el comando:
 ```bash
   unzip BookStore.zip -d ~/Proyectos/BookStore
   ```

Verifica que se haya creado una carpeta BookStore con la estructura del proyecto (carpetas como controllers, models, templates).

3. Abrir en Visual Studio Code
Selecciona Archivo > Abrir Carpeta (o File > Open Folder).
Navega hasta la carpeta BookStore descomprimida y ábrela.

Y listo ya puedes empezar a trabajar sobre el proyecto de bookstore

### 2) Instalación de Dependencias

En Visual Studio Code

1. Instala las dependencias de Python:
   ```bash
   pip install -r requirements.txt
   ```
2. Instala Docker y Docker Compose (si no están instalados):
   - En Ubuntu:
     ```bash
     sudo apt update
     sudo apt install docker.io -y
     sudo systemctl start docker
     sudo systemctl enable docker
     sudo usermod -aG docker $USER
     sudo curl -L "https://github.com/docker/compose/releases/download/v2.20.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
     sudo chmod +x /usr/local/bin/docker-compose
     ```
   - Reinicia la terminal y verifica:
     ```bash
     docker --version
     docker-compose --version
     ```

### Configuración de la Base de Datos
1. **Opción 1: Usar Amazon RDS (Recomendado)**
   - Crea una instancia de MySQL en AWS RDS desde la consola de AWS Academy.
   - Obtén el endpoint (por ejemplo, `bookstore-db.xxx.us-east-1.rds.amazonaws.com`) y las credenciales (usuario, contraseña, nombre de la base de datos).
   - Actualiza el archivo `config.py` con la conexión:
     ```python
     SQLALCHEMY_DATABASE_URI = 'mysql+pymysql://<usuario>:<contraseña>@<endpoint>/<nombre_db>'
     ```
2. **Opción 2: Usar MySQL Local**
   - Instala MySQL:
     ```bash
     sudo apt install mysql-server -y
     ```
   - Crea una base de datos y usuario:
     ```sql
     CREATE DATABASE bookstore;
     CREATE USER 'bookstore_user'@'localhost' IDENTIFIED BY 'tu_contraseña';
     GRANT ALL PRIVILEGES ON bookstore.* TO 'bookstore_user'@'localhost';
     FLUSH PRIVILEGES;
     ```
   - Actualiza `config.py` con:
     ```python
     SQLALCHEMY_DATABASE_URI = 'mysql+pymysql://bookstore_user:tu_contraseña@localhost/bookstore'
     ```

### Ejecución Local (Opcional)
1. Verifica el archivo `docker-compose.yml` (ajusta si usas RDS):
   ```yaml
   version: '3'
   services:
     app:
       build: .
       ports:
         - "5000:5000"
       depends_on:
         - db
     db:
       image: mysql:8.0
       environment:
         MYSQL_ROOT_PASSWORD: tu_contraseña
         MYSQL_DATABASE: bookstore
       volumes:
         - db_data:/var/lib/mysql
   volumes:
     db_data:
   ```
2. Inicia los contenedores:
   ```bash
   docker-compose up -d
   ```
3. Accede a la aplicación en `http://localhost:5000` para verificar que funcione.

### Notas
- Si usas RDS, asegúrate de que el Security Group de la instancia EC2 permita conexiones al puerto 3306.
- Guarda las credenciales de la base de datos en un lugar seguro y no las compartas en el repositorio público.

```

---

### Notas:
- **Flexibilidad**: Incluí ambas opciones (RDS y MySQL local) para que el lector pueda elegir según su entorno. El PDF sugiere usar servicios administrados como RDS, así que se destaca como recomendado.
- **Pasos Prácticos**: Los comandos y ejemplos son específicos y replicables, con instrucciones para Ubuntu (compatible con EC2).
- **Formato**: Uso encabezados (`##`, `###`) y bloques de código para facilitar la lectura.
- **Opcionalidad**: La ejecución local es opcional, pero útil para pruebas antes del despliegue en AWS.

¿Te parece bien esta sección? Si quieres ajustar algo (por ejemplo, omitir la ejecución local o añadir más detalles), ¡dímelo! ¿Seguimos con **Despliegue Monolítico en AWS**?