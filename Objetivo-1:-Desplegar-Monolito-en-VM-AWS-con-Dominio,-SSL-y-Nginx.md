El primer objetivo del proyecto consistió en tomar la aplicación BookStore monolítica existente y desplegarla en un entorno de nube básico pero funcional en AWS, utilizando una única Máquina Virtual (VM). Los requisitos incluían también la configuración de un dominio propio, seguridad mediante SSL y el uso de Nginx como proxy inverso.

Para visualizar el sistema y su interacción principal en esta etapa, se presenta a continuación el Diagrama de Contexto del Sistema:

![image](https://github.com/user-attachments/assets/c381f4dd-4d9f-42ea-aa9f-d397921e6f2d)

Como se ve en el diagrama, el sistema `BookStore Monolithic Application` es utilizado directamente por el `Usuario de BookStore` a través de HTTPS para realizar todas las operaciones de la plataforma.

A continuación, se detallan los pasos realizados para la configuración y despliegue:

### Configuración AWS Básica:

* **EC2 Instance:**

  * Creamos una instancia EC2
  * Configuramos el Security Group permitiendo:

    * SSH (puerto 22, desde nuestra IP)
    * HTTP (puerto 80, desde cualquier IP)
    * HTTPS (puerto 443, desde cualquier IP)
  * Asignamos una Elastic IP fija para vincularla al dominio

* **Configuración del Dominio:**

  * Adquirimos un dominio el cual apunta hacia la ip 54.198.36.108
  * Dominio final: https://www.grwmdtmfsvjyy.store/

---
### Diagrama de despliegue

A continuación, presentaremos el diagrama técnico de despliegue:
![image](https://github.com/user-attachments/assets/3a26474c-2e38-4b3f-b281-2f39dd25b3b5)

### Instalación del Software en EC2:

* **Docker:**

  * Instalamos Docker en la instancia EC2
  * Configuramos el servicio Docker para que inicie automáticamente

* **Docker Compose:**

  * Instalamos Docker Compose versión estable
  * Validamos la instalación con el comando `docker-compose --version`

* **Nginx:**

  * Instalamos y configuramos inicialmente Nginx
  * Habilitamos y probamos el servicio

La estructura interna de la aplicación monolítica, mostrando sus principales componentes ejecutables y de datos, se detalla en el siguiente Diagrama de Contenedores:

![image](https://github.com/user-attachments/assets/808adefc-40fb-4882-a1c4-eb6154d20209)

Como se observa, Nginx actúa como proxy para la aplicación web Flask, la cual a su vez interactúa con la base de datos MySQL. Ambos, la aplicación y la base de datos, corren como contenedores Docker.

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
  curl https://www.grwmdtmfsvjyy.store/
  ```

---

### Configuración del Proxy Inverso con Nginx:

* Creamos un archivo de configuración para Nginx (`/etc/nginx/sites-available/bookstore`):

  ```nginx
  server {
      listen 80;
      server_name www.grwmdtmfsvjyy.store grwmdtmfsvjyy.store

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

* Instalamos Certbot:

  ```bash
  # Ubuntu
  sudo apt install certbot python3-certbot-nginx -y
  ```

* Generamos el certificado SSL y actualizamos automáticamente Nginx:

  ```bash
  sudo certbot --nginx -d grwmdtmfsvjyy.store
  ```

* Validamos el acceso seguro a través del navegador (https://www.grwmdtmfsvjyy.store/)

* Configuramos la renovación automática del certificado:

  ```bash
  sudo certbot renew --dry-run
  ```

---

### Pruebas y Validaciones Finales del Objetivo 1:

* Verificamos completamente la aplicación accediendo al dominio configurado con HTTPS
* Probamos las funcionalidades básicas de la aplicación desplegada (registro, login, ver catálogo, comprar, etc.)