### Diseño y Refactorización:

* Dividimos la aplicación en tres microservicios:

  * Autenticación
  * Catálogo
  * Compra, pago y entrega

* Reestructuramos el código y organizamos cada microservicio en su propio directorio

### Containerización:

* Creamos Dockerfiles optimizados para cada microservicio
* Construimos las imágenes Docker y las almacenamos en AWS ECR

### Configuración del Cluster Kubernetes (EKS):

* Creamos un clúster EKS usando eksctl
* Configuramos el AWS Load Balancer Controller

### Despliegue en Kubernetes:

* Creamos manifiestos YAML para cada microservicio (Deployment, Service, ConfigMap, Secret, Ingress)
* Desplegamos todos los microservicios en el clúster EKS

### Configuración Ingress y Balanceo de Carga:

* Configuramos un Ingress Controller para enrutar el tráfico a los microservicios
* Usamos certificados SSL gestionados por AWS Certificate Manager (ACM)

### Pruebas Finales:

* Validamos integralmente la aplicación funcionando en microservicios
* Probamos la escalabilidad automática y verificamos la comunicación inter-servicios