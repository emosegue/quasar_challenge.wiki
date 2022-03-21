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

### REST API
Continuando con la hipótesis de la existencia de una capa de visualización, consideré relevante establecer correctamente los endpoints y la respuesta de cada uno mediante swagger.io. Esto permitiría descomponer el avance y que el equipo de front end pueda avanzar en paralelo, para luego cambiar el origen de datos a nuestro servicio.

Es posible acceder al API Definition mediante el siguiente [enlace](https://app.swaggerhub.com/apis/emamosegue/intelligenceservice/v1#/)

_Como dato complementario, al finalizar la implementación di con la extensión de swagger para IntelliJ que permite generar esta documentación automáticamente. Si bien no se utilizaron anotaciones en el controlador, es un paso importante mantener la documentación de la API de forma automática a partir del código._

Es posible acceder a la misma mediante el siguiente [enlace](http://intelligenceservice-env-3.eba-igkzwmap.us-east-2.elasticbeanstalk.com/swagger-ui.html)

## Implementación

### LocationController

Alcanzada esta instancia, debía implementar el método:

```java
getLocation(double[][] positions, double[] distances) : double[] calculatedPosition
```

Para ello, me puse a investigar que tipo de función matemática me permitiría realizar este cálculo y bajo que condiciones podría llegar a no efectuarse el mismo, para considerarlas como excepciones.
Finalmente di con la función "Trilateración" donde puede encontrarse documentación en el siguiente enlace a Para ello, me puse a investigar que tipo de función matemática me permitiría realizar este cálculo y bajo que condiciones podría llegar a no efectuarse el mismo, para considerarlas como excepciones.
Finalmente di con la función [Trilateración](https://es.wikipedia.org/wiki/Trilateraci%C3%B3n)

En primer instancia, intenté implementar la función por mi mismo para el caso específico de tres coordenadas y tres distancias, tomando como guía el paper [An Algebraic Solution to the Multilateration Problem](https://ciis.lcsr.jhu.edu/lib/exe/fetch.php?media=courses:446:2016:446-2016-08:algebraicmultilaterationnorrdine.pdf)
.Luego de un tiempo, me di cuenta que me iba a llevar mucho tiempo implementarla y que limitaba notablemente la escalabilidad del proyecto si a futuro quería enviarle 4, 5 o mas coordenadas a la función. Además considero que el objetivo principal del challenge no es la implementación. Por eso decidí buscar alguna librería que tuviese implementada estas operaciones. Afortunadamente di con el repositorio del usuario 
[lemminggapex](https://github.com/lemmingapex/trilateration), quien no solamente tenía la función implementada sino que también tenía implementados test unitarios con JUnit para la misma con exactamente el caso de uso que necesitaba.

Luego de hacer los test correspondientes, no pude identificar alguna entrada sobre la cual la función no pueda realizar el cálculo. De todas formas consideré la posibilidad de que devuelva una sola coordenada como caso de error.

### MessageController

Para este caso, era necesario implementar el método:

```java
getMessage(String[][] message) : decodedMessage
```

Para ser sincero, me llevó mas tiempo que el anterior, ya que el caso en que funcionaba era mas sencillo de obtener. El problema estaba en identificar aquellos casos en que no era posible calcular el mensaje.

Como la consigna dice, **puede existir un desfasaje en el mensaje**, me da a entender que cada mensaje obtenido es a lo sumo mas grande que el mensaje original.
Veamos estos casos:

```java
messageReceived1 = {"este", "es", "", "", ""}
```
  Me da a entender que este mensaje no tiene un desfasaje, ya que su primer componente es una palabra no vacía, y me da a entender que el mensaje original está compuesto por 5 palabras.

```java
messageReceived1 = {"", "", "este", "es", "", "", ""}
messageReceived2 = {"", "claro", "este", "es", "", "", ""}
```
  En este caso, no tengo evidencia suficiente para afirmar que la primer palabra de ambos mensajes no es un desfasaje. Pero se que a lo sumo el mensaje está compuesto por 6 palabras.

```java
messageReceived1 = {"", "", "este", "es", "", "", ""}
messageReceived2 = {"", "claro", "este", "es", "", "", ""}
messageReceived3 = {"claro", "", "es", "un", "", ""}
```

  En este último caso, se observa claramente como el último mensaje no tiene un desfasaje, por lo tanto la primer palabra me indica que los dos anteriores si.

¿Pero que hubiese sucedido si me ingresaba un mensaje con menos palabras? Por ejemplo
```java
messageReceived1 = {"", "", "este", "es", "", "", ""}
messageReceived2 = {"", "claro", "este", "es", "", "", ""}
messageReceived3 = {"claro", ""}
```

Esto denota claramente un error sintáctico, ya que el desfasaje puede ocurrir al comienzo del array, y como mencioné antes. El tamaño del mensaje será de a lo sumo **array.length-offset**

Por lo tanto, el primer problema que debemos detectar es que el tamaño del mensaje sea "incoherente". Esto significa que a lo sumo uno de los satélites tiene un mensaje con menos componentes que el resto (Ejemplo 4).

Para ello, se realiza una salvedad, no se considerarán mensajes de tipo {"mensaje", "mensaje", "mensaje"} por ejemplo.

Para identificar este caso, se obtienen todas las posibles palabras diferentes entre si y se considera una aproximación al tamaño del mensaje. En función de este tamaño, se eliminan los espacios en blanco que se anteponen a la primer palabra intentando dejar los arreglos con igual cantidad de componentes.

![image](https://user-images.githubusercontent.com/11935515/159174821-b9bd5ef3-fe5d-45f7-8375-1d3b2dbdd159.png)


Una vez procesado el offset, y antes de realizar el proceso de decodificación del mensaje, debemos chequear que efectivamente todas las listas tengan la misma longitud, ya que pueden existir casos en donde haya espacios al final de un mensaje, que no se consolidan en el proceso anterior.

![image](https://user-images.githubusercontent.com/11935515/159174886-164a53b3-717a-48ba-a287-99407554dd3d.png)

Si efectivamente se cumple esta precondición, se deberá recorrer la lista de listas de palabras para ir conformando el mensaje. Para ello, prioricé la performance de recorrer esta matriz la menor cantidad de veces. Alternando todas las filas para cada columna como se muestra a continuación, para la primer columna

![image](https://user-images.githubusercontent.com/11935515/159174946-7fd3be08-7e17-41d2-92ff-22f8c6f94f6c.png)

![image](https://user-images.githubusercontent.com/11935515/159174949-852f2730-f5a5-4cf2-b551-374ddb3390d5.png)

![image](https://user-images.githubusercontent.com/11935515/159174969-25f653f1-7245-41a9-b354-88df487159e5.png)

Aplicando este principio a las siguientes columnas y constatando que no existan palabras diferentes por columna, vamos decodificando el mensaje.

### IngelligenceController

El controlador es la interface al usuario para poder interactuar con los diferentes endpoints. Para poder representar la abstracción en cuanto a la interacción de datos, se definió una capa intermedia denominada dto (Data Transfer Object) en donde se define la estructura de los diferentes JSON previamente mockeados en swagger. Es importante destacar que a pesar de que en el diagrama de arquitectura, el modelo se encuentra por debajo de la capa de negocios, en este caso el dto hace uso del modelo. Esta decisión se tomó bajo el principio de DDD y para mantener la misma semántica en todo el código.


## REST API Service

Para llevar a cabo la solución, utilicé Java Spring Boot (Spring MVC).
A continuación se mencionan algunas prácticas empleadas:

* Definición de clases de interacción con usuario (dto)
* Estructura Maven en el sistema de archivos
* Uso de dependencias en artifacts dentro de pom.xml desde el Maven Repository. (Entiendo que hay otras formas de hacerlo, pero con esto es posible ejecutarlo en cualquier entorno y automáticamente descargará las dependencias necesarias).
* Manejo de excepciones de tipo Runtime.
* Manejo de responses en base a la definición del dominio, tomando como referencia [HTTP Responses Mozilla DEV](https://developer.mozilla.org/es/docs/Web/HTTP/Status)
Estructura de excepción:

```javascript
{
    "timestamp",
    "status",
    "code",
    "message",
}
```

Cabe mencionar que para los casos de success no definí un message, ya que no lo consideré relevante. En aquellos casos donde los satélites publican su información asincrónicamente, la indicación de que la misma fué recibida y registrada, es un response code 200.

## Cloud Services: AWS Elastic Beanstalk

Para trasladar la API Rest a la nube, opté por utilizar [Elastic Beanstalk](https://aws.amazon.com/es/elasticbeanstalk/) de Amazon Web Services.
Esta desición viene aparejada a que consideré que la complejidad del desafío no estaba orientada a los servicios tipo Cloud, y Elastic Beanstalk se caracteriza por su facilidad en el despliegue de aplicaciones.

Para poder acceder a los diferentes endpoints, es necesario hacerlo mediante las siguientes URLs

[test](http://intelligenceservice-env-3.eba-igkzwmap.us-east-2.elasticbeanstalk.com/intelligenceservice/v1/test)

[topsecret](http://intelligenceservice-env-3.eba-igkzwmap.us-east-2.elasticbeanstalk.com/intelligenceservice/v1/topsecret)

[topsecret_split](http://intelligenceservice-env-3.eba-igkzwmap.us-east-2.elasticbeanstalk.com/intelligenceservice/v1/topsecret_split)

[topsecret_split/{satellite_name}](http://intelligenceservice-env-3.eba-igkzwmap.us-east-2.elasticbeanstalk.com/intelligenceservice/v1/topsecret_split/{satellite_name})


## Test

Si bien esta sección aparece al final del documento, se lleva a cabo durante la etapa de implementación y al finalizar la misma.
El objetivo es poder identificar que los casos de error y que sean tratados.

### Testing Unitarios

Para realizar pruebas unitarias a los métodos implementados, se utilizo [JUnit](https://junit.org/junit5/).
El mismo está diréctamente incluido en las referencias del proyecto como  ```<artifactId>spring-boot-starter-test</artifactId>```
Los testing unitarios se realizaron para los siguientes components considerando entradas que funcionan correctamente y otras que producen error

* LocationService
* MessageService
* IntelligenceController

Es posible ejecutar los test con el siguiente comando:

```console
.\mvnw.cmd test
```

### Testing del servicio REST

Para probar el funcionamiento del servicio REST, se utilizó el cliente Postman.
En donde se definió una batería de pruebas para cada caso, chequeando que la forma en que se definió el resultado esperado, llegue al cliente.

Se adjunta dentro del documents un json con la definición para cargar sobre postman.

***
