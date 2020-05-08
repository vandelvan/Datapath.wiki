**Ciclo fetch.**

**PC**: cada subida de señal de reloj, si la entrada es mayor o igual a 0, la manda a la salida, si no, manda 0.
**ADD**: recibe una señal del pc y devuelve la señal más 4.
**MUX5**: recibe la señal compand (salida de CAND), si es 1 manda ALUresult a pc, si no, manda  ADD.
*INST_MEM**(memoria de instrucciones): recibe una dirección de memoria de PC y devuelve como instrucción la concatenación de esa dirección y las siguientes 3.

En conjunto estos cuatro elementos forman el ciclo fetch. Cada subida de la señal de reloj el PC manda las direcciones a leer a INST_MEM al mismo tiempo que manda esa misma señal al ADD, el cual le suma 4, entonces dependiendo del selector de MUX5(compand), regresa a PC la dirección anterior mas 4 o ALUresult.

**CAND**: operación and de las señales branch de UC y zf de ALU, indica si habrá un salto de instrucción o no. Señal selectora de MUX5.

**MUX1**: recibe la señal regDst de UC, si es 1 manda rd a writeRegistrer, si no, manda rt.

**REGISTRERS**(banco de registros). Banco de registros, si el enable es 1, escribe en la dirección wr(writeRegistrer) lo que proviene de la señal wd(writeData), además de que lee los datos en la posición rr1 y rr2 (readRegistrer 1 y 2), si no, solo lee los datos en la posición rr1 y rr2.

**MUX2**: tiene como señal selectora ALUsrc, que viene de UC, si es 1 manda como salida lo que viene de SIGnEXT, si no, manda rd2(readData2).

**ALU**: tiene como señal selectora la salida de ALUCONTROL, realiza las operaciones de and, or, nor, suma, resta, multiplicación, división y menor, utilizando como operandos las señales provenientes de rr1 y rr2.

**SIGNEXT**(sign extension): recibe un dato de 16 bits y lo manda a la salida como uno de 32 bits tomando en cuanta que si su bit mas significativo es 1, agrega 16 bits 1 a la izquierda, y es 0, agrega 0 de igual manera.

**ALUCONTROL**: este modulo controla las operaciones que se realizaran en ALU teniendo en cuenta dos señales, aluOp y func.
La señal de mayor jerarquía es aluOp. Si aluOp es 10(señal correspondiente a instrucciones tipo R), basándonos en la señal func determinamos que operación realizará ALU, si es 00 ignora el func y manda a hacer una suma, si es 10 ignora func y manda hacer una resta.

**UC**(unidad de control): este modulo tiene como salidas los selectores y habilitadores de otros modulos. Su función es que dependiendo de el opcode de la instrucción manda señales a los demás módulos para hacer determinadas acciones.