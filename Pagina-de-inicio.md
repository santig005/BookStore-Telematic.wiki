### Introduccion

BookStore es una aplicación web monolítica que simula un sistema de comercio electrónico para la venta distribuida de libros de segunda mano, a diferencia de tiendas como Amazon o Buscalibre, donde el stock es manejado por la empresa. Este proyecto, desarrollado como parte del curso de Tópicos Especiales en Telemática de la Universidad EAFIT, permite a los usuarios publicar sus propios libros para la venta, gestionar un catálogo, realizar compras, simular pagos y envíos. La aplicación está construida con **Flask**, utiliza una base de datos **MySQL** y se ejecuta con dos contenedores Docker (uno para la aplicación y otro para la base de datos), articulados mediante **Docker Compose**.

## Secciones de la wiki:  

- **Configuración Inicial**: Preparación del entorno y conexión a la base de datos.  
- **Despliegue Monolítico en AWS**: Implementación en EC2 con NGINX y SSL.  
- **Escalamiento de la Aplicación Monolítica**: Configuración de autoescalamiento y balanceo de carga.  
- **Refactorización a Microservicios y Despliegue en Kubernetes**: División de la app y despliegue en EKS.  

## Equipo:

- Santiago Gomez
- Victor Villadiego
- Jacobo Zuluaga
- Juan Jose Restrepo Hernandez
