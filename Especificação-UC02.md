|   | UC02 - Efetuar Venda   |
|---|---|
|  Ator | Operador  |
| Sumário  | Efetuar a venda de um produto  |
| Complexidade | Média |
|  Pré-Condições |  O produto deve estar precificado corretamente |
|  Pós-Condições |  A venda deve ser registrada após a conclusão   |
|  Ponto de Inclusão |  UC05 - Autenticação |
|  Ponto de Extensão |  UC03 - Cadastrar Produto |

### Fluxo Principal

1. O operador preenche os dados do cliente na plataforma.
2. O operador confirma o cadastro.
3. O sistema salva as informações do cliente.

### Fluxo Alternativo

2.1. Caso o cliente seja corporativo, o operador adiciona CNPJ e Inscrição Estadual no cadastro.