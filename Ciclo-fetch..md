**PC**: cada subida de señal de reloj, si la entrada es mayor o igual a 0, la manda a la salida, si no, manda 0. 

**ADD**: recibe una señal del pc y devuelve la señal más 4.

**MUX5**: recibe la señal compand (salida de CAND), si es 1 manda ALUresult a pc, si no, manda ADD. 

**INST_MEM**(memoria de instrucciones): recibe una dirección de memoria de PC y devuelve como instrucción la concatenación de esa dirección y las siguientes 3.

En conjunto estos cuatro elementos forman el ciclo fetch. Cada subida de la señal de reloj el PC manda las direcciones a leer a INST_MEM al mismo tiempo que manda esa misma señal al ADD, el cual le suma 4, entonces dependiendo del selector de MUX5(compand), regresa a PC la dirección anterior mas 4 o ALUresult.