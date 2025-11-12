Análisis de Resultados

Completa esta tabla después de ejecutar npm test:

| Formato | Tamaño Promedio | Observaciones |
|---------|-----------------|---------------|
| JSON    |  bytes       | Es fácil de leer y entender, pero ocupa más espacio por incluir nombres de campos en texto.|
| Protobuf|  bytes       | Es más liviano y rápido, aunque no se puede leer directamente porque está en formato binario.


Preguntas
1. ¿Cuál formato es más compacto? ¿Por cuánto?

El formato más compacto es Protobuf. En promedio ocupa 31 bytes menos que JSON, lo que equivale a una reducción del 46.97% del tamaño total.


2. ¿Por qué Protobuf es más pequeño que JSON?

Porque usa una codificación binaria que representa los datos con números en lugar de texto. De esa forma evita repetir nombres de campos y aprovecha mejor el espacio, haciendo que los mensajes sean mucho más livianos.


3. ¿Cuándo usarías JSON?

Usaría JSON cuando se necesite algo fácil de leer, probar o compartir entre distintas aplicaciones. Por ejemplo, en APIs web, integraciones con JavaScript o proyectos pequeños donde el tamaño del mensaje no es un problema.


4. ¿Cuándo usarías Protobuf?

Usaría Protobuf en sistemas donde se maneje gran cantidad de datos o se requiera velocidad y eficiencia, como en gRPC, microservicios, aplicaciones móviles o IoT, donde el ahorro de espacio y el rendimiento son importantes.