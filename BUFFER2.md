Buffer que forma parte de la fase de acceso a la memoria.

Este buffer recibe las siguientes señales como entrada:
* Reloj.
* Señales de control de la UC.
  * jumpI.
  * branchI.
  * memReadI.
  * memToRegI.
  * memWriteI.
  * regWriteI.
* La dirección de la siguiente instrucción a ejecutar.
* La señal ZF proveniente de la ALU.
* El resultado de las operaciones realizadas en la ALU.
* El dato almacenado en la posición rt de los registros(en el caso de la instrucción sw).
* La dirección de registro donde se guardará el resultado de la operación o dato consultado.
* La dirección de la instrucción a la cual se saltará.

Este buffer manda como salida todo lo que recibe en la entrada cada flanco de subida del reloj.