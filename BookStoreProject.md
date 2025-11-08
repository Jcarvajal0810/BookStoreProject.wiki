## Descripción general

Nuestro proyecto BookStore es una aplicación web desarrollada con una arquitectura de microservicios.
La idea principal fue dividir las funciones en varios servicios independientes que se comunican entre sí.
Cada servicio está Dockerizado y desplegado en AWS, con su propia base de datos en MongoDB Atlas.

El objetivo fue crear un sistema modular, fácil de escalar y más resistente a fallos.

El usuario entra a la página web (frontend) donde puede:


* Agregar productos al carrito.

* Realizar compras.


Cada parte de esa acción pasa por diferentes microservicios que se encargan de una tarea específica.

***

## Componentes del sistema
**SERVICIO          | FUNCIÓN**

Frontend          | Interfaz web desarrollada con React y Vite.

API Gateway       | Recibe las solicitudes del frontend y las envía al microservicio correcto.

User Service      | Maneja el registro, inicio de sesión y autenticación de usuarios.

Catalog Service   | Administra los libros, autores y géneros disponibles.

Cart Service      | Guarda los productos que el usuario agrega al carrito.

Order Service     | Crea los pedidos y los conecta con pagos e inventario.

Payment Service   | Procesa los pagos usando la pasarela PayU.

Inventory Service | Verifica el stock disponible de los productos.

RabbitMQ          | Administra la mensajería asíncrona entre microservicios.

MongoDB Atlas     | Base de datos en la nube para almacenar la información de cada servicio.

***

## Despliegue en AWS

Todos los microservicios están dockerizados y se despliegan en instancias de AWS (EC2).
Cada contenedor tiene su puerto y variables configuradas, y se comunica con MongoDB Atlas para guardar sus datos.

Además, RabbitMQ también se ejecuta como contenedor dentro de la infraestructura en AWS, sirviendo como el centro de mensajería del sistema.

***

## Comunicación entre microservicios

### Comunicación Norte–Sur (REST / gRPC)

Esta comunicación ocurre desde el usuario hacia los servicios:

* El usuario entra al frontend.

* El API Gateway recibe la solicitud y la envía al microservicio correspondiente (por ejemplo, Catalog o Order).

* Se usa HTTP (REST) y gRPC para que las respuestas sean rápidas y eficientes.

### Comunicación Este–Oeste (gRPC)

Entre microservicios que trabajan de forma directa.
Por ejemplo:

* El Order Service consulta al Inventory Service por gRPC para verificar si hay stock antes de confirmar el pedido.

### Comunicación Este–Oeste asíncrona (RabbitMQ)

Entre microservicios que trabajan por eventos, sin depender del tiempo real.
Por ejemplo:

* Cuando se crea un pedido, el Order Service envía un mensaje a RabbitMQ.

* El Payment Service escucha ese mensaje, procesa el pago y responde con otro evento.

* Así, los servicios siguen funcionando aunque alguno esté momentáneamente caído.

Esto mejora la resiliencia, el desacoplamiento y la escalabilidad del sistema.

Cada microservicio tiene su propia base de datos en MongoDB Atlas, lo cual evita dependencias entre ellos.

***

## Diagrama de arquitectura

<img width="5775" height="540" alt="Blank diagram (1)" src="https://github.com/user-attachments/assets/6b5436d0-7f6e-4529-8a16-865d90e0ab79" />

***
<img width="1705" height="540" alt="image" src="https://github.com/user-attachments/assets/0f33f0eb-61c9-46f7-8dd5-37082f0f4a08" />

***

## Conclusión

Con este proyecto logramos implementar una arquitectura moderna basada en microservicios, usando:

* Docker para contenerizar cada componente.

* AWS como entorno de despliegue.

* gRPC y REST para la comunicación directa entre servicios.

* RabbitMQ para comunicación asíncrona y manejo de eventos.

* MongoDB Atlas como base de datos distribuida en la nube.

El resultado es un sistema modular, escalable y más resistente a fallos, que demuestra cómo combinar diferentes tecnologías para construir una aplicación real en la nube.