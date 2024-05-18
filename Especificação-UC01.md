|   | UC01 - Cadastrar Cliente   |
|---|---|
|  Ator | Operador  |
| Sumário  | Cadastrar novo cliente na plataforma  |
| Complexidade | Baixa |
|  Pré-Condições |  O operador deve ter todos os dados necessários do cliente |
|  Pós-Condições |  O sistema deve salvar as informações do cliente  |
|  Ponto de Inclusão |  UC05 - Autenticação |
|  Ponto de Extensão |  UC02 - Efetuar Venda |

### Fluxo Principal

1. O operador preenche os dados do cliente na plataforma.
2. O operador confirma o cadastro.
3. O sistema salva as informações do cliente.

### Fluxo Alternativo

2.1. Caso o cliente seja corporativo, o operador adiciona CNPJ e Inscrição Estadual no cadastro.