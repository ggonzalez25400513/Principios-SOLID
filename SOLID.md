# Principios SOLID

Los principios **SOLID** son un conjunto de cinco reglas de diseño de software orientado a objetos que ayudan a crear sistemas más mantenibles, flexibles y fáciles de entender. Fueron popularizados por Robert C. Martin (Uncle Bob). 

**S - Single Responsibility Principle (SRP)** 
Principio de Responsabilidad Única 
**Definición:** Una clase debe tener una y solo una razón para cambiar. Esto significa que una clase debe realizar una única tarea o función específica dentro del software.
*Ejemplo:* Imagina una clase Factura. Esta debe encargarse de los datos de la factura, pero no de imprimir el PDF ni de guardar los datos en la base de datos. Esas deberían ser clases separadas (GeneradorPDF, RepositorioFactura).
*¿Por qué es importante?:* Reduce el acoplamiento. Si cambias el formato del PDF, no corres el riesgo de romper la lógica de cálculo de impuestos de la factura. 

**O - Open/Closed Principle (OCP)**
Principio de Abierto/Cerrado
**Definición:** Las entidades de software (clases, módulos, funciones) deben estar abiertas para la extensión, pero cerradas para la modificación.
*¿Por qué es importante?:* Permite añadir nuevas funcionalidades sin alterar el código que ya existe y que ya ha sido probado. Esto evita introducir errores (bugs) en partes del sistema que ya funcionan correctamente. Se logra usualmente mediante el uso de interfaces o herencia. 

**L - Liskov Substitution Principle (LSP)**
Principio de Sustitución de Liskov
**Definición:** Los objetos de una subclase deben poder reemplazar a los objetos de la clase base sin alterar el funcionamiento correcto del programa.
*¿Por qué es importante?:* Garantiza que la jerarquía de herencia sea lógica. Si una clase Hijo no puede hacer lo mismo que la clase Padre (o lo hace de una forma que rompe el programa), la herencia está mal diseñada. Asegura que el polimorfismo sea confiable. 

**I - Interface Segregation Principle (ISP)**
Principio de Segregación de Interfaces 
**Definición:** Ningún cliente debe ser forzado a depender de métodos que no utiliza. Es mejor tener muchas interfaces específicas que una sola interfaz general "gorda".
*¿Por qué es importante?:* Evita que las clases carguen con "peso muerto". Si una interfaz tiene 20 métodos pero tu clase solo necesita 2, estarás obligado a implementar los otros 18 vacíos, lo que ensucia el código y crea dependencias innecesarias. 

**D - Dependency Inversion Principle (DIP)**
Principio de Inversión de Dependencias
**Definición:** Las clases de alto nivel no deben depender de las clases de bajo nivel; ambas deben depender de abstracciones (interfaces). Además, las abstracciones no deben depender de los detalles, sino los detalles de las abstracciones.
*¿Por qué es importante?:* Desacopla el sistema. Si tu aplicación depende de una interfaz BaseDeDatos en lugar de la clase específica MySQL, puedes cambiar a PostgreSQL en el futuro sin tener que reescribir toda la lógica de negocio de tu aplicación. 



**Resumen de beneficios**

**Principio** 	**Beneficio Principal**
**SRP**		*Código más limpio y fácil de leer.*
**OCP**		*Facilidad para añadir nuevas funciones.*
**LSP**		*Jerarquías de clases robustas y seguras.*
**ISP**		*Interfaces ligeras y específicas.*
**DIP**		*Flexibilidad total para cambiar componentes.*
