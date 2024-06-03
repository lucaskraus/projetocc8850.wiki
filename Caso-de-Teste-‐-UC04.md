### Caso de Teste ‐ UC04
| IDENTIFICADOR DO CASO DE TESTE:  | CadCliente | |
|:---|:---|:---|
| **DESCRIÇÃO** | O operador emite um relatório de vendas no sistema. | |
| **PRÉ-CONDIÇÕES:** | **AÇÕES DO USUÁRIO:** | **PÓS-CONDIÇÕES** |
| - O sistema está acessível e a funcionalidade de cadastro de cliente está ativa. <br> - O operador deve estar autenticado na plataforma. <br>| 1. O operador acessa a funcionalidade de emissão de relatórios de vendas. 2. O operador adiciona o período de data para emissão do relatório. <br> 3. O operador confirma a solicitação para emissão do relatório. <br> 5. O sistema emite o relatório com base no período. <br> | - O sistema exibe uma mensagem de sucesso confirmando a emissão do relatório. <br> - O relatório é emitido com as informações específicas de vendas para o período informado. |
| **CRITÉRIO DE SUCESSO** | | |
| 1. Validação: O período de data foi preenchido corretamente. <br> 2. Emissão: O sistema gera e exibe o relatório de vendas com base no período fornecido. <br> 3. Fluxo Alternativo: Em caso de produto não existente ou valor maior recebido, as ações apropriadas foram realizadas e a venda foi concluída ou interrompida corretamente. | | |


### Tabela de Decisão ‐ UC04
| Id Cenário | 1 | 2 | 3 |
|:---|:---|:---|:---|
| Dt. Início| Vale | Não Vale | Vale | 
| Dt. Fim| Vale | Vale | Não Vale | 
| Pós-Condição | Relatório Emitido | Exibir mensagem de erro: "Data Início inválida" | Exibir mensagem de erro: "Data Fim inválida" | 

| Id Cenário | Roteiro de Teste |
|:---|:---|
| 1 |  1. Assegure que o operador está autenticado na plataforma e a funcionalidade de emissão de relatórios de vendas está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de emissão de relatórios de vendas. <br> 3. Adicionar um período de data válido para a emissão do relatório. <br> 4. Verificar se o sistema gera e exibe o relatório de vendas corretamente.|
| 2 | 1. Assegure que o operador está autenticado na plataforma e a funcionalidade de emissão de relatórios de vendas está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de emissão de relatórios de vendas. <br> 3. Adicionar uma data início inválida para a emissão do relatório. <br> 4. Verificar se o sistema exibe a mensagem de erro: "Data Início inválida". 
| 3 | 1. Assegure que o operador está autenticado na plataforma e a funcionalidade de emissão de relatórios de vendas está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de emissão de relatórios de vendas. <br> 3. Adicionar uma data fim inválida para a emissão do relatório. <br> 5. Verificar se o sistema exibe a mensagem de erro: "Data Fim inválida".

