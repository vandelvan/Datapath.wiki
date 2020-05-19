Este modulo controla las operaciones que se realizaran en ALU teniendo en cuenta dos señales, aluOp y opf(func). La señal de mayor jerarquía es aluOp. Si aluOp es 10(señal correspondiente a instrucciones tipo R), basándonos en la señal func determinamos que operación realizará ALU, si es 00 ignora el func y manda a hacer una suma, si es 10 ignora func y manda hacer una resta.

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

