# Features of Resiliency pattern
* Retries
* Timeouts
* Circuit Breaker
* Bulkhead

# Service Mesh
A component in microservice architecture facilitating communication between microservices along with routing rules adhering to resiliency patterns, performance monitoring and tracing. It acts as **sidecar**, which takes responsibility of handling cross-cutting features from core microservice implementation. 

The above are managed by open source **[Istio](https://istio.io/)** - which Connect, secure, control, and observe services.