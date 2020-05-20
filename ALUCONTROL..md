Este modulo decodifica la parte recibe por parte de la UC una señal de 4 bits, la cual usara para indicarle a la ALU que operacion realizar dependiendo de esta a traves de un case. Anidado con otro case que este recibe la parte de la instruccion llamada FUNCTION, podemos indicarle a la ALU que operacion realizar, esto para las instrucciones tipo R. El selector sera enviado a la ALU como 4 bits.

Salida ops(selector de ALU).

|aluOp|opf|instrucción|operación|ops|
|-----|---|-----------|---------|---|
|0000|xxxxxx|SW,LW|+|0010|
|0001|xxxxxx|BEQ|-|0110|
|0010|100100|tipo R|&|0000|
|0010|100101|tipo R|or|0001|
|0010|100000|tipo R|+|0010|
|0010|100111|tipo R|nor|0100|
|0010|000010|tipo R|*|0101|
|0010|100010|tipo R|-|0110|
|0010|011010|tipo R|/|1000|
|0010|101010|tipo R|slt|1001|
|0010|default|tipo R|NA|1111|
|0011|xxxxxx|BEGZ|a >= 0|1011|
|0100|xxxxxx|ANDI|&|0000|
|0101|xxxxxx|ORI|(or)|0001|
|0110|xxxxxx|SLTI|a<b|1001|
|0111|xxxxxx|XORI|a^b|0111|
|1000|xxxxxx|B|0|1111|
|1001|xxxxxx|LUI|b << 16|1110|
|1011|xxxxxx|BNE|a==b|1101|
|1111|xxxxxx|BNE|neg(b)|1100|

