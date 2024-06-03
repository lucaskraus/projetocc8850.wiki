### Caso de Teste ‐ UC02
| IDENTIFICADOR DO CASO DE TESTE:  | Venda001 | |
|:---|:---|:---|
| **DESCRIÇÃO** | O operador efetua a venda de um produto no sistema | |
| **PRÉ-CONDIÇÕES:** | **AÇÕES DO USUÁRIO:** | **PÓS-CONDIÇÕES** |
| - O sistema está acessível e a funcionalidade de cadastro de cliente está ativa. <br> - O produto deve estar registrado corretamente no sistema. <br> | 1. O operador valida o produto no sistema. <br> 2. O sistema confirma a existência do produto. <br> 3. O operador recebe um valor para a respectiva venda. <br> 4. O operador confirma a venda do produto, clicando em "SALVAR". <br> 5. O sistema salva as informações da venda. <br> | - O sistema exibe uma mensagem de sucesso confirmando o cadastro do cliente. <br> - O sistema armazena os dados do novo cliente na base de dados. <br> - O sistema atualiza a lista de clientes com o novo registro. |
| **CRITÉRIO DE SUCESSO** | | |
| 1. Validação: O produto foi validado e confirmado pelo sistema. <br> 2. Registro: As informações da venda foram salvas corretamente no sistema. <br> 3. Fluxo Alternativo: Em caso de produto não existente ou valor maior recebido, as ações apropriadas foram realizadas e a venda foi concluída ou interrompida corretamente. | | |


### Tabela de Decisão ‐ UC02
| Id Cenário | 1 | 2 | 3 | 4 |
|:---|:---|:---|:---|:---|
| ID | Vale | Vale | Vale | Vale |
| Produto | Vale | Não Vale | Vale | Vale |
| Valor | Vale | - | Maior | Menor | 
| Troco | - | - | Vale | Não Vale |
| Tecla | SALVAR  | SALVAR | SALVAR | SALVAR | 
| Pós-Condição | Venda Realizada | Exibir mensagem de erro: "Produto não registrado" | Venda Realizada com troco | Venda Realizada

| Id Cenário | Roteiro de Teste |
|:---|:---|
| 1 |  1. Assegure que o produto está registrado corretamente no sistema e a funcionalidade de efetuar venda está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de efetuar venda. <br> 3. Validar o produto no sistema. <br> 4. Confirmar que o sistema confirma a existência do produto. <br> 5. Receber o valor exato para a venda. <br> 6. Clique no botão "SALVAR". <br> 7. Verificar se o sistema registra a venda com sucesso. |
| 2 | 1. Assegure que o sistema está acessível e a funcionalidade de efetuar venda está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de efetuar venda. <br> 3. Validar o produto no sistema. <br> 4. Verificar que o sistema não confirma a existência do produto. <br> 5. Clique no botão "SALVAR". <br> 6. Verificar se o sistema exibe a mensagem de erro: "Produto não registrado". | 
| 3 | 1. Assegure que o produto está registrado corretamente no sistema e a funcionalidade de efetuar venda está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de efetuar venda. <br> 3. Validar o produto no sistema. <br> 4. Confirmar que o sistema confirma a existência do produto. <br> 5. Receber um valor maior que o necessário para a venda. <br> 6. Fazer a devolução do troco. <br> 7. Clique no botão "SALVAR". <br> 8. Verificar se o sistema registra a venda com sucesso, exibe a confirmação e indica a devolução do troco. | 
| 4 | 1. Assegure que o produto está registrado corretamente no sistema e a funcionalidade de efetuar venda está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de efetuar venda. <br> 3. Validar o produto no sistema. <br> 4. Confirmar que o sistema confirma a existência do produto. <br> 5. Receber um valor menor que o necessário para a venda. <br> 6. Clique no botão "SALVAR". <br> 7. Verificar se o sistema exibe a mensagem de erro devido ao valor insuficiente para concluir a venda. | 

