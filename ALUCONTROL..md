Este modulo controla las operaciones que se realizaran en ALU teniendo en cuenta dos señales, aluOp y opf(func). La señal de mayor jerarquía es aluOp. Si aluOp es 10(señal correspondiente a instrucciones tipo R), basándonos en la señal func determinamos que operación realizará ALU, si es 00 ignora el func y manda a hacer una suma, si es 10 ignora func y manda hacer una resta.

Salida ops(selector de ALU).

|aluOp|opf|instrucción|operación|ops|
|-----|---|-----------|---------|---|
|00|xxxxxx|sw y lw|+|0010|
|01|xxxxxx|beq|-|0110|
|10|100100|tipo R|&|0000|
|10|100101|tipo R|or|0001|
|10|100000|tipo R|+|0010|
|10|100111|tipo R|nor|0100|
|10|000010|tipo R|*|0101|
|10|100010|tipo R|-|0110|
|10|011010|tipo R|/|1000|
|10|101010|tipo R|slt|1001|
|10|default|tipo R|NA|1111|
|11|xxxxxx|BGTZ|a >= 0|1011|
