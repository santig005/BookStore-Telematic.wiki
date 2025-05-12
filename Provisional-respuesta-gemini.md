¡Excelente proyecto! Es un recorrido muy completo por arquitecturas monolíticas, escalables y de microservicios en AWS. Aquí te presento un paso a paso detallado para abordar cada objetivo.

**Consideraciones Generales Previas (Para todo el proyecto):**

1.  **Control de Versiones (Git):**
    *   Crea un repositorio en GitHub desde el inicio.
    *   Haz commits frecuentes para cada cambio significativo.
    *   Usa ramas (branches) si trabajas en grupo o para features grandes (ej. `objetivo1`, `objetivo2`, `refactor-microservices`).
2.  **AWS Account:** Asegúrate de tener acceso a una cuenta de AWS con los permisos necesarios (o usa AWS Academy si te lo proporcionan). Ten cuidado con los costos.
3.  **Entorno Local:** Asegúrate de que puedes correr la aplicación monolítica localmente con `docker-compose up` para entenderla bien antes de desplegarla.
4.  **Documentación (`readme.md`):** Ve documentando CADA paso que realices, los comandos que ejecutes, las configuraciones que hagas y las decisiones que tomes. Esto será la base de tu `readme.md` final. Captura pantallas.
5.  **Trabajo en Grupo:** Si es en grupo, definan roles o dividan tareas, pero asegúrense de que todos entiendan el panorama general. Usen herramientas de comunicación y gestión de tareas.

---

**Paso a Paso del Proyecto:**

**Fase 0: Preparación de la Aplicación Monolítica**

1.  **Clonar el Repositorio Base:**
    ```bash
    git clone <URL_DEL_REPO_BASE> bookstore-proyecto2
    cd bookstore-proyecto2
    git init # Si no es ya un repo git
    git remote add origin <URL_DE_TU_NUEVO_REPO_GITHUB>
    git add .
    git commit -m "Initial commit of monolithic application"
    git push -u origin main # o master
    ```
2.  **Entender la Aplicación:**
    *   Revisa `app.py`, `controllers/`, `models/`, `templates/`.
    *   Revisa `Dockerfile` y `docker-compose.yml`. Entiende cómo se construyen y orquestan los contenedores (Python/Flask y MySQL).
    *   Asegúrate de que `requirements.txt` esté completo.
3.  **Probar Localmente:**
    ```bash
    docker-compose up --build
    ```
    Accede a la aplicación en tu navegador (normalmente `http://localhost:5000` o el puerto que exponga tu `docker-compose.yml`). Prueba todas las funcionalidades: registro, login, ver catálogo, comprar (simulado), etc.
4.  **Modificaciones Iniciales (si es necesario):**
    *   **Variables de Entorno:** Es una buena práctica que la configuración de la base de datos (`config.py`) pueda leerse desde variables de entorno. Esto facilitará la conexión a RDS más adelante.
        *   En `config.py`, podrías tener algo como:
            ```python
            import os
            # ...
            SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL', 'mysql+pymysql://user:password@db/bookstoredb')
            # ...
            ```
        *   Y en `docker-compose.yml` para el servicio `app`:
            ```yaml
            services:
              app:
                # ...
                environment:
                  - DATABASE_URL=mysql+pymysql://user:password@db/bookstoredb # Opcional si el default en config.py es el mismo
                # ...
            ```

---

**Objetivo 1: Desplegar Monolito en VM AWS con Dominio, SSL y Nginx (20%)**

1.  **Configuración AWS Básica:**
    *   **EC2 Instance:**
        *   Lanza una instancia EC2 (ej. `t2.micro` o `t3.micro` con Amazon Linux 2 o Ubuntu).
        *   Security Group: Permite SSH (puerto 22 desde tu IP), HTTP (puerto 80 desde cualquier IP), HTTPS (puerto 443 desde cualquier IP).
        *   Asigna una **Elastic IP** a tu instancia. Esto es crucial para que el dominio apunte a una IP fija.
    *   **Dominio:**
        *   Consigue un dominio. Puedes usar servicios gratuitos como Freenom (para `.tk`, `.ml`, etc.) o uno de pago.
        *   Configura AWS Route 53 como tu servidor DNS (opcional pero recomendado para fácil integración con AWS). Crea una "Hosted Zone".
        *   Actualiza los Name Servers (NS) de tu registrador de dominio para que apunten a los NS de Route 53.
        *   En Route 53, crea un registro `A` para tu dominio (ej. `proyecto2.midominio.tld`) apuntando a la Elastic IP de tu EC2.
2.  **Instalar Software en EC2:**
    *   SSH a tu instancia EC2.
    *   Instala Docker:
        ```bash
        # Para Amazon Linux 2
        sudo yum update -y
        sudo amazon-linux-extras install docker -y
        sudo systemctl start docker
        sudo systemctl enable docker
        sudo usermod -a -G docker ec2-user # Sal y vuelve a entrar para que tome efecto
        ```
        ```bash
        # Para Ubuntu
        sudo apt update
        sudo apt install apt-transport-https ca-certificates curl software-properties-common -y
        curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
        sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
        sudo apt update
        sudo apt install docker-ce -y
        sudo systemctl start docker
        sudo systemctl enable docker
        sudo usermod -aG docker $USER # Sal y vuelve a entrar
        ```
    *   Instala Docker Compose:
        ```bash
        sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose # Verifica la última versión
        sudo chmod +x /usr/local/bin/docker-compose
        docker-compose --version
        ```
    *   Instala Nginx:
        ```bash
        # Para Amazon Linux 2
        sudo amazon-linux-extras install nginx1 -y
        sudo systemctl start nginx
        sudo systemctl enable nginx
        ```
        ```bash
        # Para Ubuntu
        sudo apt update
        sudo apt install nginx -y
        sudo systemctl start nginx
        sudo systemctl enable nginx
        ```
3.  **Desplegar la Aplicación Monolítica en EC2:**
    *   Clona tu repositorio Git en la instancia EC2:
        ```bash
        git clone <URL_DE_TU_REPO_GITHUB>
        cd bookstore-proyecto2
        ```
    *   Ejecuta la aplicación con Docker Compose:
        ```bash
        docker-compose up -d
        ```
    *   Verifica que la aplicación corre localmente en la VM (ej. `curl http://localhost:5000` si 5000 es el puerto expuesto por tu `docker-compose.yml` para la app).
4.  **Configurar Nginx como Proxy Inverso:**
    *   Crea un archivo de configuración para Nginx (ej. `/etc/nginx/conf.d/bookstore.conf` o edita `/etc/nginx/sites-available/default` y crea un symlink en `sites-enabled` si usas Ubuntu).
        ```nginx
        server {
            listen 80;
            server_name proyecto2.midominio.tld; # Reemplaza con tu dominio

            location / {
                proxy_pass http://127.0.0.1:5000; # Asume que tu app Flask corre en el puerto 5000
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
            }
        }
        ```
    *   Prueba la configuración de Nginx y reinicia:
        ```bash
        sudo nginx -t
        sudo systemctl restart nginx
        ```
    *   Ahora deberías poder acceder a tu aplicación vía `http://proyecto2.midominio.tld`.
5.  **Configurar SSL con Let's Encrypt (Certbot):**
    *   Instala Certbot:
        ```bash
        # Para Amazon Linux 2
        sudo yum install -y certbot python2-certbot-nginx # O python3-certbot-nginx si tienes python3
        ```
        ```bash
        # Para Ubuntu
        sudo apt install certbot python3-certbot-nginx -y
        ```
    *   Obtén e instala el certificado:
        ```bash
        sudo certbot --nginx -d proyecto2.midominio.tld # Sigue las instrucciones
        ```
        Esto debería modificar tu configuración de Nginx para HTTPS y configurar la redirección.
    *   Configura la renovación automática (Certbot usualmente lo hace):
        ```bash
        sudo certbot renew --dry-run # Para probar
        # (Usualmente se agrega un cron job o systemd timer)
        ```
    *   Verifica que puedes acceder a `https://proyecto2.midominio.tld`.

---

**Objetivo 2: Escalamiento en Nube del Monolito (30%)**
*Mantendrás el dominio y certificado del Objetivo 1, pero ahora detrás de un Load Balancer.*

1.  **Base de Datos Administrada (AWS RDS):**
    *   Crea una instancia de RDS para MySQL.
        *   Elige un tamaño adecuado (puede ser `db.t3.micro` para empezar).
        *   Configura un nombre de usuario y contraseña.
        *   **Importante: Security Group:** Configura el security group de RDS para permitir conexiones en el puerto 3306 desde el security group de tus instancias EC2 (que crearás para el ASG). *No lo expongas públicamente.*
    *   Una vez creada, obtén el **endpoint** de la base de datos.
    *   **Migración de Datos (Opcional/Recomendado):** Si tienes datos en tu MySQL de Docker, migralos a RDS. Puedes usar `mysqldump` o herramientas como AWS DMS. Para este proyecto, podrías empezar con una BD vacía.
2.  **Sistema de Archivos Compartidos (AWS EFS para NFS):**
    *   Crea un sistema de archivos EFS.
    *   Crea **Mount Targets** en las mismas subredes (y AZs) donde correrán tus EC2s.
    *   **Security Group:** Configura el security group de los mount targets para permitir tráfico NFS (puerto 2049) desde el security group de tus EC2s.
    *   *¿Qué compartir?* Analiza tu aplicación. Si los usuarios suben imágenes de libros, o si hay archivos de sesión que necesiten ser compartidos entre instancias, EFS es el lugar. Si no hay nada así, podrías montar un directorio vacío solo para cumplir el requisito, o considerar si los "assets" de los libros (ej. portadas) deberían estar aquí.
3.  **Preparar AMI para Auto Scaling Group (ASG):**
    *   Lanza una nueva instancia EC2 (o usa la del Objetivo 1 como base, pero limpia la config de Nginx si vas a usar ALB para SSL termination).
    *   Instala Docker, Docker Compose y `amazon-efs-utils` (para montar EFS).
        ```bash
        # Amazon Linux 2
        sudo yum install -y amazon-efs-utils
        ```
        ```bash
        # Ubuntu
        sudo apt install nfs-common -y # o amazon-efs-utils si está disponible/necesario
        ```
    *   Clona tu código.
    *   **Modifica `docker-compose.yml`:**
        *   **Quita el servicio `db` (MySQL).** La base de datos ahora es RDS.
        *   **Actualiza variables de entorno para la app:**
            ```yaml
            services:
              app:
                # ...
                environment:
                  - DATABASE_URL=mysql+pymysql://RDS_USER:RDS_PASSWORD@RDS_ENDPOINT/bookstoredb
                # ...
                # Si usas EFS para archivos, mapea un volumen:
                # volumes:
                #  - /mnt/efs/book_uploads:/app/uploads
            ```
            (Asegúrate que `config.py` use `DATABASE_URL`).
    *   **Configura el montaje de EFS al inicio:**
        *   Crea el directorio de montaje, ej: `sudo mkdir /mnt/efs`
        *   Edita `/etc/fstab` para montar EFS automáticamente al arrancar (usa el DNS del EFS File System ID):
            ```
            fs-xxxxxxxx.efs.region.amazonaws.com:/ /mnt/efs nfs4 nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport,_netdev 0 0
            ```
            Reemplaza `fs-xxxxxxxx.efs.region.amazonaws.com` con tu ID de EFS.
        *   Prueba el montaje: `sudo mount -a -t nfs4` (o reinicia la instancia).
    *   **Script de inicio (User Data o dentro de la AMI):** Asegúrate que al iniciar la instancia, se navegue al directorio de la app y se ejecute `docker-compose up -d`.
    *   Una vez que la instancia esté configurada y la app funcione con RDS y EFS, **crea una AMI** desde esta instancia.
4.  **Configurar Auto Scaling:**
    *   **Launch Template/Configuration:**
        *   Crea un Launch Template (preferido) o Launch Configuration usando la AMI que creaste.
        *   Selecciona un tipo de instancia.
        *   Asigna el Security Group que permite HTTP/HTTPS (desde el ALB) y acceso a RDS/EFS.
        *   Asegúrate que las instancias tengan un IAM Role que les permita interactuar con otros servicios AWS si es necesario (ej. CloudWatch logs).
    *   **Auto Scaling Group (ASG):**
        *   Crea un ASG usando el Launch Template.
        *   Configura el tamaño deseado, mínimo (ej. 2 para alta disponibilidad) y máximo.
        *   Selecciona las VPC y subredes (en al menos dos Availability Zones).
        *   Configura políticas de escalamiento (ej. basado en CPU promedio).
5.  **Configurar Application Load Balancer (ALB):**
    *   Crea un Target Group:
        *   Protocolo HTTP, puerto de tu aplicación Flask (ej. 5000).
        *   Selecciona la VPC.
        *   Configura health checks (ej. a una ruta `/health` en tu app, o `/` si no tienes una específica).
    *   Crea un ALB:
        *   Scheme: internet-facing.
        *   Listeners:
            *   HTTP (80): Redirigir a HTTPS 443.
            *   HTTPS (443):
                *   Forward to: el Target Group que creaste.
                *   Security Policy: Elige una moderna.
                *   **SSL Certificate:** Usa AWS Certificate Manager (ACM) para aprovisionar un certificado SSL gratuito para tu dominio (`proyecto2.midominio.tld`). Valídalo vía DNS (más fácil si usas Route 53) o email.
        *   Selecciona las subredes (mismas que el ASG, en al menos dos AZs).
        *   Asigna un Security Group al ALB (permite HTTP 80 y HTTPS 443 desde 0.0.0.0/0).
    *   **Conecta ASG al ALB:** Edita tu ASG y en "Load balancing", asócialo con el Target Group del ALB.
6.  **Actualizar DNS:**
    *   En Route 53, cambia el registro `A` de tu dominio para que ahora sea un **Alias** que apunte al DNS name de tu ALB.
7.  **Pruebas:**
    *   Accede a `https://proyecto2.midominio.tld`.
    *   Verifica que el escalamiento funciona (ej. aumentando la carga o cambiando manualmente el "desired count" del ASG).
    *   Prueba la tolerancia a fallos (terminando una instancia y viendo que el ALB redirige a la otra).

---

**Objetivo 3: Reingeniería a Microservicios y Despliegue en Kubernetes (EKS) (50%)**
*Conservarás mucho de lo del Objetivo 2 (RDS, EFS, ALB gestionado por Kubernetes Ingress).*

1.  **Diseño y Refactorización de Microservicios:**
    *   **Identifica los Servicios (ya dados):**
        *   **Microservicio 1: Autenticación** (`register`, `login`, `logout`).
            *   Controladores: `auth_controller.py`.
            *   Modelos: `user.py`.
            *   Templates: `login.html`, `register.html`.
        *   **Microservicio 2: Catálogo** (visualizar oferta de libros).
            *   Controladores: `book_controller.py` (parcialmente, la parte de visualización).
            *   Modelos: `book.py`.
            *   Templates: `catalog.html`, `home.html` (si muestra libros), `add_book.html`, `edit_book.html`, `my_books.html`.
        *   **Microservicio 3: Compra, Pago y Entrega.**
            *   Controladores: `purchase_controller.py`, `payment_controller.py`, `delivery_controller.py`.
            *   Modelos: `purchase.py`, `payment.py`, `delivery.py`, `delivery_assignment.py`.
            *   Templates: `delivery_options.html`, `payment.html`.
    *   **Estructura de Proyectos:** Crea directorios separados para cada microservicio. Cada uno tendrá:
        *   Su propia `app.py` (Flask).
        *   Sus propios `controllers/`, `models/`, `templates/` (copiados y adaptados del monolito).
        *   Su propio `Dockerfile`.
        *   Su propio `requirements.txt` (solo con las dependencias que necesita).
    *   **Comunicación Inter-Servicios:**
        *   **REST APIs:** Los servicios se comunicarán entre sí mediante llamadas HTTP.
            *   Ej: El servicio de Catálogo/Compra podría necesitar verificar si un usuario está autenticado llamando a un endpoint del servicio de Autenticación.
            *   El servicio de Autenticación podría devolver un JWT, que los otros servicios pueden validar.
        *   **Configuración:** Cada microservicio necesitará saber las URLs de los otros servicios con los que interactúa. Esto se gestionará con variables de entorno en Kubernetes.
    *   **Base de Datos:**
        *   Inicialmente, los 3 microservicios pueden compartir la misma instancia RDS y la misma base de datos (`bookstoredb`). A largo plazo, se buscaría separar los datos, pero para este proyecto, compartir está bien. Asegúrate que los modelos no tengan conflictos (ya estaban en el mismo monolito).
        *   Cada microservicio se conectará a RDS usando el mismo `DATABASE_URL` que en el Objetivo 2.
    *   **Adaptar Código:**
        *   Elimina código no relevante de cada microservicio.
        *   Actualiza URLs en templates y redirects para reflejar la nueva estructura (ej. `/auth/login`, `/catalog/books`, `/orders/checkout`).
        *   Implementa los endpoints API necesarios para la comunicación inter-servicios.
2.  **Containerizar los Microservicios:**
    *   Para cada microservicio, crea un `Dockerfile` optimizado.
    *   Construye las imágenes Docker para cada microservicio:
        ```bash
        docker build -t auth-service:v1 ./auth-service-directory
        docker build -t catalog-service:v1 ./catalog-service-directory
        docker build -t order-service:v1 ./order-service-directory
        ```
    *   **AWS ECR (Elastic Container Registry):**
        *   Crea repositorios en ECR para cada microservicio.
        *   Etiqueta y sube tus imágenes a ECR:
            ```bash
            aws ecr get-login-password --region <tu-region> | docker login --username AWS --password-stdin <tu-aws-account-id>.dkr.ecr.<tu-region>.amazonaws.com
            docker tag auth-service:v1 <tu-aws-account-id>.dkr.ecr.<tu-region>.amazonaws.com/auth-service:v1
            docker push <tu-aws-account-id>.dkr.ecr.<tu-region>.amazonaws.com/auth-service:v1
            # Repite para catalog-service y order-service
            ```
3.  **Configurar Cluster Kubernetes (AWS EKS):**
    *   Usa `eksctl` para crear un cluster EKS (es la forma más sencilla):
        ```bash
        eksctl create cluster --name bookstore-cluster \
                           --region <tu-region> \
                           --nodegroup-name standard-workers \
                           --node-type t3.medium \
                           --nodes 2 \
                           --nodes-min 1 \
                           --nodes-max 3 \
                           --managed
        ```
        (Ajusta `--node-type`, `--nodes`, etc. según sea necesario). Esto puede tardar 15-20 minutos.
    *   Configura `kubectl` para comunicarte con tu cluster:
        ```bash
        aws eks --region <tu-region> update-kubeconfig --name bookstore-cluster
        kubectl get svc # Para probar la conexión
        ```
    *   **AWS Load Balancer Controller:** Instala el AWS Load Balancer Controller en tu cluster EKS. Esto permitirá que Kubernetes cree ALBs automáticamente a través de objetos Ingress. Sigue la documentación oficial de AWS para esto.
4.  **Crear Archivos de Manifiesto Kubernetes (`.yaml`):**
    *   Para cada microservicio, necesitarás:
        *   **`Deployment.yaml`:**
            *   Define el número de réplicas.
            *   Especifica la imagen Docker de ECR.
            *   Configura variables de entorno (ej. `DATABASE_URL`, URLs de otros servicios, secretos para JWT).
            *   Define `readinessProbe` y `livenessProbe`.
            *   Si usas EFS: Configura `volumeMounts` y `volumes` (ver paso de EFS con EKS).
        *   **`Service.yaml`:**
            *   Tipo `ClusterIP` para exponer el servicio internamente en el cluster.
        *   **`HorizontalPodAutoscaler.yaml` (HPA):**
            *   Define políticas de escalamiento para cada Deployment (ej. basado en CPU o métricas personalizadas).
    *   **`ConfigMap.yaml` / `Secret.yaml`:**
        *   Para configuraciones no sensibles (ej. URLs de otros servicios, nombres de BD).
        *   Para secretos (ej. `DATABASE_URL` completo con contraseña, claves JWT).
    *   **EFS con EKS (si es necesario):**
        *   Instala el **Amazon EFS CSI driver** en tu cluster EKS.
        *   Crea un `StorageClass.yaml` para EFS.
        *   Crea un `PersistentVolume.yaml` (PV) que apunte a tu EFS existente.
        *   Crea un `PersistentVolumeClaim.yaml` (PVC) para que tus pods lo soliciten.
        *   Actualiza los `Deployment.yaml` para usar el PVC.
    *   **`Ingress.yaml`:**
        *   Define reglas para enrutar el tráfico externo a tus servicios.
        *   Usa anotaciones para el AWS Load Balancer Controller (para que cree un ALB).
        *   Configura SSL usando un certificado de ACM (referenciado en las anotaciones).
        *   Ejemplo de rutas:
            *   `proyecto2.midominio.tld/auth/*` -> `auth-service`
            *   `proyecto2.midominio.tld/catalog/*` -> `catalog-service`
            *   `proyecto2.midominio.tld/orders/*` -> `order-service`
            *   `proyecto2.midominio.tld/` -> quizás al `catalog-service` o a un servicio UI dedicado si lo tuvieras.
5.  **Desplegar en EKS:**
    *   Aplica los manifiestos:
        ```bash
        kubectl apply -f auth-service-deployment.yaml
        kubectl apply -f auth-service-service.yaml
        # ... y así para todos los archivos y todos los servicios
        # O aplica un directorio entero:
        kubectl apply -k ./kubernetes-manifests/ # Si usas Kustomize
        # O
        kubectl apply -R -f ./kubernetes-manifests/ # Recursivamente
        ```
    *   Verifica el estado:
        ```bash
        kubectl get pods -w
        kubectl get svc
        kubectl get ingress
        kubectl get hpa
        kubectl logs <nombre-del-pod>
        ```
    *   Una vez que el Ingress tenga una dirección (DNS del ALB), actualiza tu registro en Route 53 para que `proyecto2.midominio.tld` apunte (como Alias) a este nuevo ALB.
6.  **Pruebas:**
    *   Prueba todas las funcionalidades a través de `https://proyecto2.midominio.tld`.
    *   Prueba el escalamiento de cada microservicio según sus HPAs.

---

**Entregables:**

*   **Proyecto 2 funcionando en los 3 ambientes:** Asegúrate que cada objetivo sea demostrable.
*   **GitHub:** Repo bien organizado, con commits claros, y el código para cada etapa (quizás usando tags o ramas para cada objetivo). Incluye todos los manifiestos de Kubernetes, scripts, etc.
*   **Video Sustentación:** Explica la arquitectura de cada objetivo, el proceso de despliegue, los desafíos y cómo los resolviste. Muestra la aplicación funcionando.
*   **Archivo `readme.md` detallado:** Este es CRUCIAL. Debe explicar todo el desarrollo y despliegue:
    *   Introducción.
    *   Arquitectura de la aplicación original.
    *   Para cada objetivo:
        *   Descripción de la arquitectura implementada (diagramas son útiles).
        *   Pasos detallados del despliegue (comandos clave, configuraciones importantes).
        *   Archivos de configuración relevantes (Nginx, `docker-compose.yml`, `*.yaml` de K8s).
        *   Decisiones de diseño tomadas.
        *   Desafíos y soluciones.
    *   Conclusiones.

**Recursos Adicionales:**

*   **AWS Academy:** Aprovecha al máximo los laboratorios y material.
*   **Documentación de AWS:** Para EC2, RDS, EFS, ALB, ECR, EKS, Route 53, ACM, IAM, etc.
*   **Documentación de Docker y Docker Compose.**
*   **Documentación de Kubernetes (`kubernetes.io`).**
*   **Tutoriales de `eksctl` y AWS Load Balancer Controller.**

Este es un proyecto ambicioso pero muy formativo. ¡Mucho éxito! Empieza pronto y ve paso a paso.