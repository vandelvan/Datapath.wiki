(Unidad de control). Este modulo tiene como salidas los selectores y habilitadores de otros modulos. Su función es que dependiendo de el opcode de la instrucción manda señales a los demás módulos para hacer determinadas acciones.
Las señales que manda son: 
* RegDst(Activa Mux 1)
* Branch(Activa Compuerta AND)
* MemRead(Activa el leer la MD)
* MemToReg(Activa Mux 3)
* AluOP(Manda la opercion a la ALUControl de los tipo I)
* MemWrite(Activa el escribir en la MD)
* AluSRC(Activa el Mux 2)
* RegWrite(Activa escribir en el banco de registros)

Estas señales pasan a cambiar dependiendo del OPCODE de las instrucciones.
