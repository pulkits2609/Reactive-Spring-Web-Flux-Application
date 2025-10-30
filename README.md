Spring WebFlux Reactive Application
AIM:

Create a basic Reactive Application using Spring WebFlux and Project Reactor.
Build REST APIs with endpoints for fetching all products and a single product using Flux and Mono.

THEORY:

Reactive programming is a non-blocking, event-driven way of handling data asynchronously.
Spring WebFlux provides support for building reactive web applications on top of Project Reactor, which introduces:

Flux → handles a stream of multiple elements

Mono → handles a single element

These APIs can process multiple requests simultaneously without waiting, improving system performance and scalability.

PROJECT STRUCTURE:
src/
 └── main/
     └── java/com/example/reactivedemo/
         ├── ReactiveDemoApplication.java
         ├── model/Product.java
         ├── service/ProductService.java
         └── controller/ProductController.java

API ENDPOINTS:
Endpoint	Method	Description	Reactive Type
/products	GET	Fetch all products	Flux
/products/{id}	GET	Fetch one product by ID	Mono
/products/stream (optional)	GET	Stream all products one by one	Flux (streaming)
SAMPLE OUTPUTS:
➤ GET /products
[
  {"id":"1","name":"Laptop","price":55000.0},
  {"id":"2","name":"Mobile","price":25000.0},
  {"id":"3","name":"Headphones","price":2000.0}
]

➤ GET /products/2
{"id":"2","name":"Mobile","price":25000.0}

CONCLUSION:

Using Spring WebFlux with Project Reactor, we built non-blocking REST APIs that handle data reactively.
Flux and Mono make the system asynchronous, responsive, and scalable, perfect for modern reactive architectures.

RUNNING THE PROJECT:
mvn spring-boot:run


Then visit:

🌐 http://localhost:8080/products → all products

🌐 http://localhost:8080/products/1 → single product