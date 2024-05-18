|   | UC02 - Efetuar Venda   |
|---|---|
|  Ator | Operador  |
| Sumário  | Efetuar a venda de um produto  |
| Complexidade | Média |
|  Pré-Condições |  O produto deve estar registrado corretamente no sistema |
|  Pós-Condições |  A venda deve ser registrada após a conclusão   |
|  Ponto de Inclusão |  UC05 - Autenticação |
|  Ponto de Extensão |  UC03 - Cadastrar Produto |

### Fluxo Principal

1. O operador valida o produto precificado.
2. O sistema confirma a existência do produto.
3. O operador recebe um valor para a respectiva venda.
4. O operador confirma a venda do produto.
5. O sistema salva as informações da venda.

### Fluxo Alternativo

2.1. O sistema não confirma a existência produto pois o mesmo não está cadastrado corretamente.
2.2. A venda não é concluída.

***

3.1. O operador recebe o valor maior que o necessário para a venda.<br>
3.2. O operador faz a devolução do troco.<br>
3.3. (Segue para o passo 4).<br>
