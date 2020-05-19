Tiene como señal selectora la salida de ALUCONTROL, realiza las operaciones de and, or, nor, suma, resta, multiplicación, división y menor, utilizando como operandos las señales provenientes de rr1 y rr2.

Salida res.
|Selector|Operación|
|--------|---------|
|0000|a & b|
|0001|a | b|
|0010| a + b|
|0011| a % b|
|0100|~(a | b)|
|0101|a * b|
|0110|a - b|
|0111|a ^ b|
|1000|a / b|
|1001|a < b|
|1011|a <= 0|
|1100|~b|
|1101|a==b|
|1110|b << 16|
|1111|res=32'd0|
|default|res =32'dx|

Salida zf.

|res|zf|
|---|--|
|res==0|1|
|otro caso|0|