| **INSTRUCCIÓN**  | **TIPO** | **SINTAXIS** | **COMENTARIO** | **OPCODE[31:26]** | **FUNCTION[5:0]** |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Add  | R  | Add $rd,$rs,$rt  | Suma los registros RT y RS y los guarda en RD  | 000000 | 100000 |
| Sub  | R  | Sub $rd,$rs,$rt  | Resta el registro RT a RS y los guarda en RD  | 000000 | 100010 |
| Mul  | R  | Mul $rd,$rs,$rt  | Multiplica los registro RT y RS y los guarda en RD  | 000000 | 000010 |
| Div  | R  | Div $rd,$rs,$rt  | Divide el registro RT a RS y los guarda en RD  | 000000 | 011010 |
