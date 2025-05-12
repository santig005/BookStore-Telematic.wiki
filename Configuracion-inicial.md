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
2. Instala Docker y Docker Compose:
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

## 3) Configuración de la Base de Datos
Amazon RDS

Crea una instancia de MySQL en AWS RDS desde la consola de AWS Academy.
Obtén las credenciales (usuario, contraseña, endpoint y nombre de la base de datos). Ejemplo de endpoint: bookstore-db.xxx.us-east-1.rds.amazonaws.com.
Actualiza el archivo config.py con la conexión a RDS:
```bash
SQLALCHEMY_DATABASE_URI = 'mysql+pymysql://<usuario>:<contraseña>@<endpoint>/<nombre_db>'
```

## 4) Ejecución Local 
Ajusta el archivo docker-compose.yml para usar RDS
Como usamos RDS, no necesitamos un contenedor local para la base de datos. Modifica docker-compose.yml así:
yaml

```bash
version: '3'
services:
  app:
    build: .
    ports:
      - "5000:5000"
    env_file:
      - .env
```

Inicia los contenedores
Ejecuta:
```bash
docker-compose up -d
```

Verifica la ejecución
Abre un navegador y accede a http://localhost:5000.

Si todo está configurado correctamente, deberías ver la interfaz de BookStore.
Detén los contenedores
Cuando termines, detén los contenedores:
```bash
docker-compose down
```
