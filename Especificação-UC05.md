|   | UC05 - Autenticação   |
|---|---|
|  Ator | Operador  |
| Sumário  | O operador se autentica na plataforma  |
| Complexidade | Baixa |
|  Pré-Condições |  O operador deve ter credenciais válidas no sistema |
|  Pós-Condições |  O operador tem acesso as funcionalidades do sistema  |
|  Ponto de Inclusão |  - |
|  Ponto de Extensão |  - |

### Fluxo Principal

1. O operador insere suas credenciais no sistema.
2. O sistema valida as credenciais do operador.
3. O sistema concede acesso ao operador para as suas funcionalidades.


***

### Fluxo Alternativo

1.1. O operador insere credenciais inválidas.<br>
1.2. O sistema notifica que as credenciais são inválidas.<br>
1.3. (Retorna ao passo 1).<br>