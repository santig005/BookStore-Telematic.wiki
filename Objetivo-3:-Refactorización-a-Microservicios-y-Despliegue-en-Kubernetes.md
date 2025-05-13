Este objetivo representó un cambio significativo en la forma en que estructuramos nuestra aplicación. Pasamos de un enfoque monolítico a una arquitectura basada en microservicios, cada uno especializado en una función del negocio. Esto nos permitió ganar flexibilidad, independencia en despliegues, y un mayor control sobre la escalabilidad de cada componente.

![image](https://github.com/user-attachments/assets/0b64320f-128b-418e-aa2e-70ff3c60547d)

![image](https://github.com/user-attachments/assets/d5a0ce53-1a81-4a75-bbbb-9cc34dbd2df3)

### Diseño y Refactorización:

* Identificamos tres áreas funcionales claras dentro de la aplicación: autenticación, catálogo de libros, y gestión de compras y entregas.
* Refactorizamos el código original y lo organizamos en tres microservicios separados, cada uno con su propio entorno de ejecución y dependencias.
* Establecimos convenciones para las rutas y para la comunicación entre servicios utilizando APIs REST.

### Diagrama de despliegue:

EL diagrama de despliegue que hicimos para estos microservicios en Kubernetes (EKS):
![image](https://github.com/user-attachments/assets/e8ba03c1-a5a6-4e9d-8657-3cbd196e530f)

### Containerización:

* Creamos Dockerfiles personalizados para cada microservicio, asegurando que cada imagen fuera lo más liviana y eficiente posible.
* Subimos las imágenes a AWS Elastic Container Registry (ECR), permitiéndonos mantener control centralizado y seguro sobre nuestras versiones.

### Configuración del Cluster Kubernetes (EKS):

* Creamos un clúster EKS usando `eksctl`, que nos permitió gestionar los microservicios de forma dinámica.
* Instalamos el AWS Load Balancer Controller para facilitar la integración de servicios externos mediante recursos Ingress.

### Despliegue en Kubernetes:

* Desarrollamos archivos de manifiesto YAML para cada microservicio incluyendo recursos como Deployments, Services, ConfigMaps y Secrets.
* Aplicamos políticas de escalamiento automático utilizando HorizontalPodAutoscaler para ajustar la cantidad de pods en función del uso de CPU.

### Configuración Ingress y Balanceo de Carga:

* Configuramos un Ingress Controller con rutas bien definidas para redirigir tráfico hacia el microservicio correspondiente.
* Asociamos certificados SSL a través de ACM para mantener comunicaciones seguras en todo momento.

### Pruebas Finales:

* Validamos que los servicios pudieran escalar de manera independiente y comunicarse entre sí sin problemas.
* Comprobamos que la interfaz del usuario seguía siendo fluida, incluso con múltiples pods levantados en paralelo por cada servicio.