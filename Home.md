### ¿Qué diferencia a Javascript de cualquier otro lenguaje de programación?

Javascript se utiliza principalmente para crear aplicaciones y páginas web interactivas, permitiendo a los desarrolladores crear una interfaz dinámica. Javascript, es el único lenguaje de programación que un navegador puede comprender directamente, es decir, sin necesidad de una compilación previa, esto hace que sea un lenguaje cómodo y ágil, ya que requiere de menos tiempo de espera a la hora de testear, al no ser necesario el proceso de compilación. Otra diferencia clave es que como he mencionado anteriormente, Javascript ha sido diseñado para funcionar en navegador, ergo, es un lenguaje de lado del cliente. Por ello, no será necesaria la comunicación con el servidor ni el uso de herramientas, software o instalaciones, dando lugar a un lenguaje versátil y accesible.

![](https://d8it4huxumps7.cloudfront.net/uploads/images/64df6c8580958_js_history_2.jpg?d=2000x2000)





### ¿Cuáles son algunos tipos de datos JS?

Javascript, al igual que otros idiomas, clasifica los datos en diversas categorías.
Cada una de estas categorías tiene sus funciones y propiedades y se conocen como tipos de datos. No es necesario especificar los tipo de datos como en otros lenguajes, javascript detecta el tipo de datos del que se trata de forma automática. Los tipos de datos serían los siguientes:

![](https://www.edureka.co/blog/wp-content/uploads/2012/09/data-types-in-python.png)

**Boolean:** Solo pueden tener dos valores: ‘true’ y ‘false’.


**Null:** Solo puede tener un valor: ‘null’. Representa un valor nulo o ‘vacío’. A diferencia de ‘undefined’, ‘null’ si está definido, pero carece de valor.


**Undefined:** Por defecto, una variable a la que no se le ha asignado un valor, tiene el valor de ‘undefined’.


**Number**: Cualquier valor numérico puede incluirse, ya sean números enteros, decimales o fracciones ( 12, 3.14, ⅘…). No es necesario el uso de comillas(‘’),


**String:** Una secuencia de caracteres, usualmente palabras o frases. Podemos convertir un número en ‘string’ usando comillas (‘232’).


**Symbol:** Similar a los ‘string’, pero único e inmutable.


**Object:** Los objetos son colecciones de métodos y propiedades. Una forma de verlo, es como una variable especial que puede contener más variables en su interior. De esta forma, tenemos la posibilidad de organizar múltiples variables de la misma temática en el interior de un objeto. Dentro de un objeto podemos utilizar cualquier tipo de datos de los nombrados anteriormente, incluso otros objetos, dando lugar a objetos anidados. Para declarar los objetos es necesario el uso de las llaves ({}). 
Los objetos son mutables, por lo que podemos hacer cambios y referenciar  mediante la notación con puntos. **ejemplo:**


    var usuario = {
      nombre: 'John',
      edad: 41,
      premium: true,
      direccion: {
        ciudad: 'NY',
        calle: 123,
        piso: 4
      }
    }


    console.log(usuario)
    console.log(usuario.direccion.piso)
    usuario.direccion.piso = 7
    console.log(usuario.direccion.piso)




### ¿Cuáles son las tres funciones de String en JS?

Javascript dispone de funciones incorporadas con diversas utilidades. Mediante su uso podemos alterar y modificar datos de forma rápida y eficiente, ya que nos ahorra crear el código nosotros mismos. Algunas de estas funciones son exclusivas de las cadenas(‘string’), entre otras:


**charAT():** La función charAt() devuelve el carácter del índice especificado en una cadena.


**concat():** concat() une dos o más cadenas.


**replace():** La función replace() reemplaza un valor especificado con otro en una cadena.


![](https://res.cloudinary.com/practicaldev/image/fetch/s--2DIgT16o--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_800/https://dev-to-uploads.s3.amazonaws.com/uploads/articles/9uipu1jzsre87i5463nl.png)




### ¿Qué es un condicional?


Un condicional nos permite agregar condiciones y aplicar distintos bloques de código en función de si estas se cumplen o no, creando así una programación más dinámica. Estas condiciones por lo general serán la comparación de unos valores y para ello utilizaremos los operadores de comparación,

![](https://help.displayr.com/hc/article_attachments/360007651156)

Otro componente vital es la estructura ‘if’. Esta solo ejecutará el bloque de código si la condición que haya después de ‘if’ se cumple (es decir que el valor booleano sea de ‘True’). Después del ‘if’ hay que añadir la condición entre paréntesis, y a continuación el bloque de código entre llaves({}), además cabe destacar la importancia de una indentación correcta a la hora de escribir el código para evitar errores.


    if (hora < 14) {
      saludo = "¡Buenos días!";
    }


También existe la opción de añadir la sentencia ‘else’ que ejecutará el código si la condición del if anterior no se cumple(tiene un valor booleano de ‘false').


    if (hora < 14) {
      saludo = "¡Buenos días!";
    } else {
      saludo = "¡Buenas Tardes!";
    }


Asimismo podemos utilizar la sentencia ‘else if’ para encadenar varias condiciones después de la ‘if’ inicial. Solo la primera condición en cumplirse será la que se ejecute.


    if (time < 14) {
      greeting = "¡Buenos días!";
    } else if (time < 20) {
      greeting = "¡Buenas Tardes!";
    } else {
      greeting = "¡Buenas Noches!";
    }


Si la sentencia ‘if/else’ es demasiado larga, existe una opción más adecuada debido a una sintaxis más limpia, la sentencia switch. Esta sentencia realiza diferentes acciones dependiendo de las condiciones. Switch compara el valor de una expresión con cada caso de la estructura. Cada uno de los casos tiene asignado un bloque de código,el cual se ejecuta en caso de que la expresión coincida con el caso. Si los casos múltiples coinciden con la instrucción switch, se utilizará el primer caso que coincida con la expresión. Es necesario utilizar la palabra clave ‘break’ después de cada caso, de no hacerlo, el equipo continuará a través de las sentencias switch incluso si se encuentra una coincidencia, lo que causará un error. cabe destacar también la palabra clave ‘default’ que ejecutará código predeterminado en caso de que la función no coincida con ningún caso. Solo puede haber un default y su uso es opcional pero se recomienda para cubrir todas las situaciones.


    switch ("Manzanas") {
      case "Naranjas":
        console.log("El kilogramo de naranjas cuesta $0.59.");
        break;
      case "Manzanas":
        console.log("El kilogramo de manzanas cuesta $0.32.");
        break;
      case "Platanos":
        console.log("El kilogramo de platanos cuesta $0.48.");
        break;
      case "Cerezas":
        console.log("El kilogramo de cerezas cuesta $3.00.");
        break;
      case "Mangos":
      case "Papayas":
        console.log("El kilogramo de mangos y papayas cuesta $2.79.");
        break;
      default:
        console.log("No disponible");
    }




### ¿Qué es un operador ternario?

El operador ternario es una forma alternativa de crear condicionales simples ‘if/else’. Este operador nos permite escribir código más compacto y breve dando lugar a condicionales de una única línea. 

El operador ternario se divide en tres partes:
**Condición:**La expresión que se evalúa y devuelve un valor booleano.
**Valor verdadero:** Valor que se ejecuta si el resultados de la condición es ‘true’.
**Valor falso:** Valor que se ejecuta si el resultados de la condición es ‘false’. 

La sintaxis de un operador ternario es la siguiente:

condición ? valor verdadero : valor falso;

**Ejemplo:** 

    let nota = 7;

    let calificacion = nota < 5 ? "suspendido" : "aprobado";

    console.log(calificacion);



El operador ternario Puede utilizarse para crear condicionales compuestas, pero no es recomendable puesto que el código no es muy legible.





### ¿Cuál es la diferencia entre una declaración de función y una expresión de función?

Ambas se utilizan para definir una función, pero tienen ligeras diferencias. Las expresiones son más modulares, pueden moverse y crearse sobre la marcha, por el contrario las declaraciones son algo más fijas.

![](https://dmitripavlutin.com/static/eedf18e1626b32484390cdfe2448bba7/59014/cover-2.png)

**Declaración de función:** 
* Es necesario que la función tenga un nombre.
* No requiere asignarse a una variable.
* Se ejecuta antes que cualquier tipo de código.
* Se puede acceder a la función de la declaración de función antes y después de la definición.
* No puede anidarse en bloques de código, por lo que tienen que estar fuera.

**Ejemplo:**


    function sayHi() {
      console.log( "Hola" );
    }


**Expresión de función:**


* No disponen de nombre, por ello también se las conoce como funciones anónimas.
* La expresión de función se almacena en una variable.
* Solo se ejecuta cuando el intérprete llega a la línea de código en la que se encuentra.
* Solo se puede acceder a la función de la expresión de función después de la definición.
* Hay que añadir un punto y coma (;) al final.


**Ejemplo:**

    let sayHi = function() {
      console.log( "Hola" );
    };




### ¿Qué es la palabra clave "this" en JS?

‘this’ es una palabra clave que hace referencia al contexto donde se ejecuta, su finalidad varía dependiendo de la forma y lugar en el que la utilicemos.
Normalmente se utiliza en métodos de objetos, donde hace referencia al objeto del que el método forma parte. En funciones anónimas hace referencia al objeto global.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQfyGGASPliQn4q2a4PmL_jfG88P50JBfuPlw&s)







