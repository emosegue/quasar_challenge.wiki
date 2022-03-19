# Challenge Backend: Fuego de Quasar

A continuación se explica una solución propuesta para el challenge con una explicación detallada de todas las decisiones de diseño e implementación llevadas a cabo.

## Diseño

Antes de comenzar con el proyecto, me dispuse a diseñar y planificar como iba a llevar a cabo la solución:

### Arquitectura
Basándome en el alcance del proyecto, tomé la decisión de utilizar una arquitectura en capas. A continuación se presenta el diagrama de la misma, desde el punto de vista de arquitectura, consideré agregar de forma hipotética tres capas que definirían posiblemente una aplicación final 

![architecture](https://github.com/emosegue/quasar_challenge/blob/master/documents/architecture.jpg)

Para poder representar conceptualmente la solución, a continuación se presenta el diagrama de clases con las entidades del dominio:

![class](https://github.com/emosegue/quasar_challenge/blob/master/documents/class.jpg)

Consideraciones:
1.  Si bien en la aplicación la clase Spacecraft no se instancia en ningún momento, ya que no tiene ninguna operación explícita ni de verificación. Consideré apropiado modelarla e implementarla dado que cumple un rol importante en el dominio y cualquier implementación podría llegar a requerirlo. 

2. Tanto Carrier como Satellite son subclases de Spacecraft, a pesar de que actualmente solo comparten Position, ambas son del mismo tipo y dado el dominio podría agregarse a futuro una nueva clase que comparta responsabilidades en común con alguna ya implementada.

### REST
Para poder definir los endpoints correctamente y validar los diagramas generados, utilicé swagger.io para definir la estructura y el endpoint de la información.
Es posible acceder a la misma mediante el siguiente [enlace](https://app.swaggerhub.com/apis/emamosegue/intelligenceservice/v1#/)

## Implementación

### LocationController

Alcanzada esta instancia, debía implementar el método:

```java
getLocation(double[][] positions, double[] distances) : double[] calculatedPosition
```

Para ello, me puse a investigar que tipo de función matemática me permitiría realizar este cálculo y bajo que condiciones podría llegar a no efectuarse el mismo, para considerarlas como excepciones.
Finalmente di con la función "Trilateración" donde puede encontrarse documentación en el siguiente enlace a Para ello, me puse a investigar que tipo de función matemática me permitiría realizar este cálculo y bajo que condiciones podría llegar a no efectuarse el mismo, para considerarlas como excepciones.
Finalmente di con la función [Trilateración](https://es.wikipedia.org/wiki/Trilateración/)

En primer instancia, intenté implementar la función por mi mismo para el caso específico de tres coordenadas y tres distancias, tomando como guía el paper [An Algebraic Solution to the Multilateration Problem](https://ciis.lcsr.jhu.edu/lib/exe/fetch.php?media=courses:446:2016:446-2016-08:algebraicmultilaterationnorrdine.pdf)
.Luego de un tiempo, me di cuenta que me iba a llevar mucho tiempo implementarla y que limitaba notablemente la escalabilidad del proyecto si a futuro quería enviarle 4, 5 o mas coordenadas a la función. Además considero que el objetivo principal del challenge no es la implementación. Por eso decidí buscar alguna librería que tuviese implementada estas operaciones. Afortunadamente di con el repositorio del usuario 
[lemminggapex](https://github.com/lemmingapex/trilateration), quien no solamente tenía la función implementada sino que también tenía implementados test unitarios con JUnit para la misma con exactamente el caso de uso que necesitaba.

Luego de hacer los test correspondientes, identifiqué que cuando la función no puede calcular ambas componentes, simplemente devuelve una sola. Lo cual es condición suficiente para indicar al usuario que no es posible llevar a cabo el cálculo.

### MessageController

Para este caso, era necesario implementar el método:

```java
getMessage(String[][] message) : decodedMessage
```

Para ser sincero, me llevó mas tiempo que el anterior, ya que el caso en que funcionaba era mas sencillo de obtener. El problema estaba en identificar aquellos casos en que no era posible calcular el mensaje.

Como la consigna dice, **puede existir un desfasaje en el mensaje**, me da a entender que cada mensaje obtenido es a lo sumo mas grande que el mensaje original.
Veamos estos casos:

1. 

```java
messageReceived1 = {"este", "es", "", "", ""}
```
  Me da a entender que este mensaje no tiene un desfasaje, ya que su primer componente es una palabra no vacía, y me da a entender que el mensaje original está compuesto por 5 palabras.

2. 
```java
messageReceived1 = {"", "", "este", "es", "", "", ""}
messageReceived2 = {"", "claro", "este", "es", "", "", ""}
```
  En este caso, no tengo evidencia suficiente para afirmar que la primer palabra de ambos mensajes no es un desfasaje. Pero se que a lo sumo el mensaje está compuesto por 6 palabras.

3. 
```java
messageReceived1 = {"", "", "este", "es", "", "", ""}
messageReceived2 = {"", "claro", "este", "es", "", "", ""}
messageReceived3 = {"claro", "", "es", "un", "", ""}
```

  En este último caso, se observa claramente como el último mensaje no tiene un desfasaje, por lo tanto la primer palabra me indica que los dos anteriores si.


4. 
¿Pero que hubiese sucedido si me ingresaba un mensaje con menos palabras? Por ejemplo
```java
messageReceived1 = {"", "", "este", "es", "", "", ""}
messageReceived2 = {"", "claro", "este", "es", "", "", ""}
messageReceived3 = {"claro", ""}
```

Esto denota claramente un error sintáctico, ya que el desfasaje puede ocurrir al comienzo del array, y como mencioné antes. El tamaño del mensaje será de a lo sumo **array.length-offset**

Por lo tanto, el primer problema que debemos detectar es que el tamaño del mensaje sea incoherente.
Para ello, se realiza una salvedad, no se considerarán mensajes de tipo {"mensaje", "mensaje", "mensaje"} ya que no tiene coherencia.

Para esto, se obtienen todas las posibles palabras diferentes entre si y se considera una aproximación al posible tamaño del mensaje.

### IngelligenceController


## REST API

Para llevar a cabo la solución, utilicé Java Spring Boot.
Mas precisamente, utilicé Spring MVC.



## Cloud Services: AWS Elastic Beanstalk

Para trasladar la API Rest a la nube, opté por utilizar [Elastic Beanstalk](https://aws.amazon.com/es/elasticbeanstalk/) de Amazon Web Services.
Esta desición viene aparejada a que consideré que la complejidad del desafío no estaba orientada a los servicios tipo Cloud, y Elastic Beanstalk se caracteriza por su facilidad en el despliegue de aplicaciones.

## Testing

### Testing Unitarios

Para realizar pruebas unitarias a los métodos implementados, se utilizo [JUnit](https://junit.org/junit5/).
En el entregable se incluye un paquete dedicado al testing junto con una batería de pruebas que representan los posibles escenarios de éxito y error.

### Testing del servicio REST

Para probar el servicio se utilizo [Apache JMETER](https://jmeter.apache.org/)

***
