Los elementos del diario tienen un identificador único generado al azar. Debe ser al azar porque cada dispositivo genera sus propios identificadores aunque el usuario tenga la cuenta abierta en varios dispositivos. 

Para que un identificador nuevo no coincida con uno ya existente al generarlo al azar, es necesario que el tamaño del identificador sea grande. 

Pero esto tiene la contrapartida de que identificadores tan grandes son incómodos de manejar. En este contexto, grande significa que tiene muchos dígitos.

Es posible satisfacer ambas condiciones si se reduce el número de dígitos.

Una forma sencilla de presentar un número con menos dígitos es representarlo en una base numérica que tenga más símbolos:

   Si número en base 10 (10 símbolos) tiene 20 dígitos, en base 64 (64 símbolos) tendrá *menos* dígitos. 

   Esto ocurre porque cada vez que el número es mayor que los símbolos disponibles, es necesario añadir un nuevo dígito.

      Ejemplo:    

           base 10: *26* ---> base 64: *a* 

En el sistema los identificadores se generan en base 10, pero se muestran en base 64 en el interfaz para que tengan 3 dígitos en la mayoría de los casos.

Un identificador de tres dígitos es fácil de anotar e incluso de memorizar.