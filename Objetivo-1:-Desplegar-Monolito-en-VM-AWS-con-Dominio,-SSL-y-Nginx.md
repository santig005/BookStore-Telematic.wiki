## Documentación del Proyecto BookStore - Separada por Objetivos

---

## Objetivo 1: Desplegar Monolito en VM AWS con Dominio, SSL y Nginx

### Configuración AWS Básica:

* **EC2 Instance:**

  * Creamos una instancia EC2.
  * Configuramos el Security Group permitiendo:

    * SSH (puerto 22, desde nuestra IP).
    * HTTP (puerto 80, desde cualquier IP).
    * HTTPS (puerto 443, desde cualquier IP).
  * Asignamos una Elastic IP fija para vincularla al dominio.

* **Configuración del Dominio:**

  * Adquirimos un dominio.
  * Creamos una Hosted Zone en AWS Route 53.
  * Apuntamos los servidores NS del registrador de dominio hacia Route 53.
  * Creamos un registro `A` apuntando a la Elastic IP asignada.

---

### Instalación del Software en EC2:

* **Docker:**

  * Instalamos Docker en la instancia EC2 (Amazon Linux 2 o Ubuntu).
  * Configuramos el servicio Docker para que inicie automáticamente.

* **Docker Compose:**

  * Instalamos Docker Compose versión estable.
  * Validamos la instalación con el comando `docker-compose --version`.

* **Nginx:**

  * Instalamos y configuramos inicialmente Nginx.
  * Habilitamos y probamos el servicio.

---

### Despliegue del Monolito en EC2:

* Clonamos el repositorio Git del proyecto:

  ```bash
  git clone <URL_de_nuestro_repo>
  cd bookstore-proyecto2
  ```

* Ejecutamos la aplicación usando Docker Compose:

  ```bash
  docker-compose up -d
  ```

* Validamos que la aplicación esté funcionando localmente (dentro de EC2):

  ```bash
  curl http://localhost:5000
  ```

---

### Configuración del Proxy Inverso con Nginx:

* Creamos un archivo de configuración para Nginx (`/etc/nginx/conf.d/bookstore.conf`):

  ```nginx
  server {
      listen 80;
      server_name proyecto2.midominio.tld;

      location / {
          proxy_pass http://127.0.0.1:5000;
          proxy_set_header Host $host;
          proxy_set_header X-Real-IP $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header X-Forwarded-Proto $scheme;
      }
  }
  ```

* Verificamos la configuración y reiniciamos Nginx:

  ```bash
  sudo nginx -t
  sudo systemctl restart nginx
  ```

---

### Configuración SSL con Let’s Encrypt (Certbot):

* Instalamos Certbot (según el sistema operativo de nuestra EC2):

  ```bash
  # Amazon Linux 2
  sudo yum install -y certbot python2-certbot-nginx
  ```

  ```bash
  # Ubuntu
  sudo apt install certbot python3-certbot-nginx -y
  ```

* Generamos el certificado SSL y actualizamos automáticamente Nginx:

  ```bash
  sudo certbot --nginx -d proyecto2.midominio.tld
  ```

* Validamos el acceso seguro a través del navegador (`https://proyecto2.midominio.tld`).

* Configuramos la renovación automática del certificado:

  ```bash
  sudo certbot renew --dry-run
  ```

---

### Pruebas y Validaciones Finales del Objetivo 1:

* Verificamos completamente la aplicación accediendo al dominio configurado con HTTPS.
* Probamos las funcionalidades básicas de la aplicación desplegada (registro, login, ver catálogo, comprar, etc.).

---

Cada objetivo se detallará ampliamente en el archivo `readme.md` final, con pasos específicos, comandos utilizados, configuraciones relevantes, diagramas de arquitectura, decisiones tomadas, desafíos y soluciones, asegurando claridad y seguimiento de cada fase del proyecto.
