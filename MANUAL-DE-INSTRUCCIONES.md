| **INSTRUCCIÓN**  | **TIPO** | **SINTAXIS** | **COMENTARIO** | **OPCODE[31:26]** | **FUNCTION[5:0]** |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Add  | R  | Add $rd,$rs,$rt  | Suma los registros RT y RS y los guarda en RD  | 000000 | 100000 |
| Sub  | R  | Sub $rd,$rs,$rt  | Resta el registro RT a RS y los guarda en RD  | 000000 | 100010 |
| Mul  | R  | Mul $rd,$rs,$rt  | Multiplica los registro RT y RS y los guarda en RD  | 000000 | 000010 |
| Div  | R  | Div $rd,$rs,$rt  | Divide el registro RT a RS y los guarda en RD  | 000000 | 011010 |
| Or  | R  | Or $rd,$rs,$rt  | Hace comparación lógica bitwise OR entre RT y RS y lo va guardando en RD  | 000000 | 100101 |
| Nor  | R  | Nor $rd,$rs,$rt  | Hace comparación lógica bitwise OR entre RT y RS, lo invierte y lo va guardando en RD  | 000000 | 100111 |
| And  | R  | And $rd,$rs,$rt  | Hace comparación lógica bitwise AND entre RT y RS y lo va guardando en RD  | 000000 | 100100 |
| Xor  | R  | Xor $rd,$rs,$rt  | Hace comparación lógica bitwise XOR entre RT y RS, lo invierte y lo va guardando en RD  | 000000 | 100110 | 
| Nop  | R  | Nop  | No hace nada  | 000000 | 000000 |
| Slt  | R  | Slt $rd,$rs,$rt  | Hace comparación si RT es mayor a RS, el valor booleano de la comparación lo guarda en RD  | 000000 | 101010 |
