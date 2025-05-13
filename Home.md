
**Introducción**

Para el curso "ST0263 – Tópicos Especiales en Telemática", se nos proporcionó como punto de partida una aplicación monolítica funcional que simula un sistema de e-commerce para la venta de libros de segunda mano, denominado "BookStore". Esta aplicación inicial, aunque funcional en un entorno local con Docker, presentaba las limitaciones inherentes a una arquitectura monolítica en términos de escalabilidad, despliegue y tolerancia a fallos.

El presente proyecto aborda la evolución de esta aplicación base a través de tres objetivos principales, diseñados para explorar y aplicar conceptos clave de arquitecturas en la nube utilizando Amazon Web Services (AWS):

1.  **Desplegar el monolito inicial** en una infraestructura básica de nube (una única máquina virtual EC2) con acceso seguro vía HTTPS y un dominio propio, estableciendo así una línea base operativa.
2.  **Implementar la escalabilidad horizontal y alta disponibilidad** para la aplicación monolítica, utilizando servicios administrados de AWS como Application Load Balancer (ALB), Auto Scaling Groups (ASG), bases de datos relacionales (RDS) y sistemas de archivos compartidos (EFS).
3.  **Realizar una reingeniería de la arquitectura monolítica hacia un enfoque de microservicios.** Para este tercer y más avanzado objetivo, se requería separar la lógica de negocio original en tres servicios independientes (Autenticación, Catálogo, y Compra/Pago/Entrega), containerizarlos individualmente y desplegarlos en un clúster de Kubernetes (Amazon EKS) para una gestión y escalabilidad más granular y moderna.

Este recorrido práctico permitió contrastar diferentes estrategias de despliegue y escalado, desde la simplicidad inicial del monolito hasta la complejidad y flexibilidad de los microservicios orquestados en la nube.


## Equipo:

- Santiago Gomez
- Victor Villadiego
- Jacobo Zuluaga
- Juan Jose Restrepo Hernandez

## Secciones de la wiki:  

- **Configuración Inicial**: Preparación del entorno y conexión a la base de datos.  
- **Despliegue Monolítico en AWS**: Implementación en EC2 con NGINX y SSL.  
- **Escalamiento de la Aplicación Monolítica**: Configuración de autoescalamiento y balanceo de carga.  
- **Refactorización a Microservicios y Despliegue en Kubernetes**: División de la app y despliegue en EKS.  