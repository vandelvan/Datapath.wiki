Este buffer forma parte de la fase de write back o de escritura en registros.

Las señales de entrada que recibe son:
* clk.
* Señales de control.
  * memToRegI.
  * regWriteI.
* El dato leido de la memoria de datos.
* El resultado de las operaciones realizadas en la ALU.
* La dirección de escritura en registros.

Cada flanco de subida del reloj el buffer manda como salida los datos que recibió de entrada.