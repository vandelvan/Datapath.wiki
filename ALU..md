Tiene como señal selectora la salida de ALUCONTROL, realiza las operaciones de and, or, nor, suma, resta, multiplicación, división y menor, utilizando como operandos las señales provenientes de rr1 y rr2.

Salida res.
|selector|operación|
|--------|---------|
|0000|a & b|
|0001|a | b|
|0010| a + b|
|0100|~(a | b)|
|0101|a * b|
|0110|a - b|
|0111|a ^ b|
|1000|a / b|
|1001|a < b|
|1011|a >= 0|
|1101|res=32'd0|
|1110|res=32'b11111111111111111111111111111111|
|1111|res=32'dx|
|default|res =32'dx|

Salida zf.

|res|zf|
|---|--|
|res==0|1|
|otro caso|0|