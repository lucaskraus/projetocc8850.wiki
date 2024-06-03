### Caso de Teste ‐ UC03
| IDENTIFICADOR DO CASO DE TESTE:  | CadProduto| |
|:---|:---|:---|
| **DESCRIÇÃO** | O operador cadastra um novo produto no sistema | |
| **PRÉ-CONDIÇÕES:** | **AÇÕES DO USUÁRIO:** | **PÓS-CONDIÇÕES** |
| - O sistema está acessível e a funcionalidade de cadastro de cliente está ativa. <br> - O operador deve ter o preço e descrição para o produto. <br> | 1. O operador acessa a funcionalidade de cadastro de produto. <br> 2. O operador adiciona a descrição do produto. <br> 3. O operador adiciona o valor do produto (numérico). <br> 4. O operador clica em "SALVAR" | - O sistema exibe uma mensagem de sucesso confirmando o cadastro do cliente. <br> - O sistema armazena os dados do novo produto na base de dados. <br> - O sistema atualiza a lista de produtos com o novo registro. |
| **CRITÉRIO DE SUCESSO** | | |
| 1. Validação: O campo "Descrição" foi preenchido corretamente. <br> 2. Validação: O campo "Valor" foi preenchido corretamente e de forma numérica. <br> 3. Registro: As informações do produto foram salvas corretamente no sistema. <br> 4. Confirmação: O sistema gera um ID para o produto e confirma o cadastro.| | |


### Tabela de Decisão ‐ UC03
| Id Cenário | 1 | 2 | 3 |
|:---|:---|:---|:---|
| ID | Vale | Vale | Vale |
| Descrição | Vale | Não Vale | Vale | 
| Valor | Vale  | Vale | Não Vale | 
| Tecla | SALVAR  | SALVAR | SALVAR |
| Pós-Condição | Produto Cadastrado | Exibir mensagem de erro: "Descrição inválida" | Exibir mensagem de erro: "Valor inválido"|

## Roteiros

| Id Cenário | Roteiro de Teste |
|:---|:---|
| 1 |  1. Assegure que o sistema está acessível e a funcionalidade de cadastro de produto está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de cadastro de produto. <br> 3. Adicionar a descrição do produto. <br> 4. Adicionar o valor do produto (numérico). <br> 5. Clique no botão "SALVAR". <br> 6. Verificar se o sistema adiciona um ID ao produto, salva as informações e confirma o cadastro.|
| 2 | 1. Assegure que o sistema está acessível e a funcionalidade de cadastro de produto está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de cadastro de produto. <br> 3. Adicionar uma descrição inválida do produto. <br> 4. Adicionar o valor do produto (numérico). <br> 5. Clique no botão "SALVAR". <br> 6. Verificar se o sistema exibe a mensagem de erro: "Descrição inválida".|
| 3 | 1. Assegure que o sistema está acessível e a funcionalidade de cadastro de produto está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de cadastro de produto. <br> 3. Adicionar a descrição do produto. <br> 4. Adicionar um valor inválido do produto (não numérico). <br> 5. Clique no botão "SALVAR". <br> 6. Verificar se o sistema exibe a mensagem de erro: "Valor inválido".|


