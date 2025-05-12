El contenido detallado que iría específicamente en el **Objetivo 1** según lo que compartiste anteriormente sería el siguiente:

---

## **Objetivo 1: Desplegar Monolito en VM AWS con Dominio, SSL y Nginx**

### **Configuración AWS Básica:**

* **EC2 Instance:**

  * Lanzar una instancia EC2 (tipo recomendado: `t2.micro` o `t3.micro` con Amazon Linux 2 o Ubuntu).
  * Configurar Security Group permitiendo:

    * SSH (puerto 22, desde tu IP).
    * HTTP (puerto 80, desde cualquier IP).
    * HTTPS (puerto 443, desde cualquier IP).
  * Asignar una Elastic IP fija para vincular al dominio.

* **Configuración del Dominio (Route 53):**

  * Adquirir un dominio (Freenom o proveedor pago).
  * Crear una Hosted Zone en AWS Route 53.
  * Apuntar los servidores NS del registrador de dominio hacia Route 53.
  * Crear un registro `A` apuntando al Elastic IP asignado.

---

### **Instalación del Software en EC2:**

* **Docker:**

  * Instalación Docker en EC2 (Amazon Linux 2 o Ubuntu).
  * Configuración inicial del servicio Docker (habilitar inicio automático).

* **Docker Compose:**

  * Instalación de Docker Compose versión estable.
  * Validación instalación con comando `docker-compose --version`.

* **Nginx:**

  * Instalación y configuración inicial de Nginx.
  * Habilitación y prueba del servicio.

---

### **Despliegue del Monolito en EC2:**

* Clonado del repositorio Git del proyecto:

  ```bash
  git clone <URL_de_tu_repo>
  cd bookstore-proyecto2
  ```

* Ejecución de la aplicación usando Docker Compose:

  ```bash
  docker-compose up -d
  ```

* Validación que la aplicación está funcionando localmente (dentro de EC2):

  ```bash
  curl http://localhost:5000
  ```

---

### **Configuración del Proxy Inverso con Nginx:**

* Crear archivo configuración Nginx (`/etc/nginx/conf.d/bookstore.conf`):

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

* Verificar configuración y reiniciar Nginx:

  ```bash
  sudo nginx -t
  sudo systemctl restart nginx
  ```

---

### **Configuración SSL con Let’s Encrypt (Certbot):**

* Instalación de Certbot (según SO de tu EC2):

  ```bash
  # Amazon Linux 2
  sudo yum install -y certbot python2-certbot-nginx
  ```

  ```bash
  # Ubuntu
  sudo apt install certbot python3-certbot-nginx -y
  ```

* Generar certificado SSL y actualizar automáticamente Nginx:

  ```bash
  sudo certbot --nginx -d proyecto2.midominio.tld
  ```

* Validar acceso seguro a través del navegador (`https://proyecto2.midominio.tld`).

* Configurar renovación automática del certificado:

  ```bash
  sudo certbot renew --dry-run
  ```

---

### **Pruebas y Validaciones Finales del Objetivo 1:**

* Verificación completa de la aplicación accediendo al dominio configurado con HTTPS.
* Prueba de funcionalidades básicas de la aplicación desplegada (registro, login, ver catálogo, comprar, etc.).

---

