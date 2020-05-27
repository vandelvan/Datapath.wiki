| **INSTRUCCIÓN**  | **TIPO** | **SINTAXIS** | **COMENTARIO** | **OPCODE[31:26]** | **FUNCTION[5:0]** |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| ADD  | R  | ADD $rd,$rs,$rt  | Suma los registros RT y RS y los guarda en RD  | 000000 | 100000 |
| ADDU  | R  | ADDU $rd,$rs,$rt  | Suma los registros RT y RS y los guarda sin importarle el signo en RD  | 000000 | 100001 |
| SUB  | R  | SUB $rd,$rs,$rt  | Resta el registro RT a RS y los guarda en RD  | 000000 | 100010 |
| SUBU  | R  | SUBU $rd,$rs,$rt  | Resta el registro RT a RS y los guarda sin importarle el signo en RD  | 000000 | 100011 |
| MUL  | R  | MUL $rd,$rs,$rt  | Multiplica los registro RT y RS y los guarda en RD  | 000000 | 000010 |
| DIV  | R  | DIV $rd,$rs,$rt  | Divide el registro RT a RS y los guarda en RD  | 000000 | 011010 |
| MOD  | R  | MOD $rd,$rs,$rt  | Saca el modulo del registro RT entre RS y los guarda en RD  | 000000 | 011011 |
| OR  | R  | OR $rd,$rs,$rt  | Hace comparación lógica bitwise OR entre RT y RS y lo va guardando en RD  | 000000 | 100101 |
| NOR  | R  | NOR $rd,$rs,$rt  | Hace comparación lógica bitwise OR entre RT y RS, lo invierte y lo va guardando en RD  | 000000 | 100111 |
| AND  | R  | AND $rd,$rs,$rt  | Hace comparación lógica bitwise AND entre RT y RS y lo va guardando en RD  | 000000 | 100100 |
| XOR  | R  | XOR $rd,$rs,$rt  | Hace comparación lógica bitwise XOR entre RT y RS, lo invierte y lo va guardando en RD  | 000000 | 100110 | 
| NOP  | R  | NOP  | No hace nada  | 000000 | 000000 |
| SLT  | R  | SLT $rd,$rs,$rt  | Hace comparación si RT es mayor a RS, el valor booleano de la comparación lo guarda en RD  | 000000 | 101010 |
| SLTU  | R  | SLTU $rd,$rs,$rt  | Hace comparación si RT es mayor a RS, el valor booleano de la comparación lo guarda sin importarle el signo en RD  | 000000 | 101011 |
| BITSWAP  | R  | BITSWAP $rd,$rt  | Invierte los bits de RT y los guarda en la misma posición en RD  | 011111 | 100000 |
| J | J | J Objetivo | Hace un salto hasta la instruccion calculada | 000010 | NULL |
| ADDI  | I  | ADDI $rt,$rs,inmediate  | Suma el registro RS y el dato inmediato y lo guarda en RT  | 001000 | NULL |
| ADDIU  | I  | ADDIU $rt,$rs,inmediate  | Suma el registro RS y el dato inmediato y lo guarda sin importarle el signo en RT  | 001001 | NULL |
| ANDI  | I  | ANDI $rt,$rs,inmediate  | Hace comparación lógica bitwise AND entre RS y el dato inmediato y lo va guardando en RT  | 001100 | NULL |
| ORI  | I  | ORI $rt,$rs,inmediate  | Hace comparación lógica bitwise OR entre RS y el dato inmediato y lo va guardando en RT  | 001101 | NULL |
| XORI  | I  | XORI $rt,$rs,inmediate  | Hace comparación lógica bitwise XOR entre RS y el dato inmediato y lo va guardando en RT  | 001110 | NULL |
| SLTI  | I  | SLTI $rt,$rs,inmediate  | Hace comparación si el dato inmediato es mayor a RS y, el valor booleano de la comparación lo guarda en RT  | 001010 | NULL |
| SLTIU  | I  | SLTIU $rt,$rs,inmediate  | Hace comparación si RS es mayor al dato inmediato y, el valor booleano de la comparación lo guarda sin importarle el signo en RT  | 001011 | NULL |
| B  | I  | BEQ compensador  | Suma el compensador * 4 al PC para dar saltos sin ninguna condicion  | 000011 | NULL |
| BEQ  | I  | BEQ $rt,$rs,compensador  | Hace comparación si RS es igual a RT y, en caso de que sea TRUE suma el compensador * 4 al PC para dar saltos, en caso de false, no hace nada.  | 000100 | NULL |
| BNE  | I  | BEQ $rt,$rs,compensador  | Hace comparación si RS es desigual a RT y, en caso de que sea TRUE suma el compensador * 4 al PC para dar saltos, en caso de false, no hace nada.  | 000101 | NULL |
| BGEZ  | I  | BGEZ $rs,compensador  | Hace comparación si RS es igual o mayor a 0 y, en caso de que sea TRUE suma el compensador * 4 al PC para dar saltos, en caso de false, no hace nada.  | 000001 | NULL |
| LUI  | I  | LW $rt,inmediato  | Toma el dato inmediato, lo recorre 16 bits a la izquierda y lo guarda en RT  | 001111 | NULL |
| LW  | I  | LW $rt,$rs,compensador  | Suma lo que haya en el registro $RS con el dato inmediato, para obtener una dirección en la MD y el dato de esa dirección, guardarlo en RT  | 100011 | NULL |
| SW  | I  | SW $rt,$rs,compensador  | Suma lo que haya en el registro $RS con el dato inmediato, para obtener una dirección, el dato de RT se guardará en la MD con la dirección calculada | 101011 | NULL |
