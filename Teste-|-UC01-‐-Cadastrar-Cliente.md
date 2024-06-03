### Caso de Teste ‐ UC01
| IDENTIFICADOR DO CASO DE TESTE:  | Cadastro001 | |
|:---|:---|:---|
| **DESCRIÇÃO** | O operador realiza o cadastro de um novo cliente no sistema | |
| **PRÉ-CONDIÇÕES:** | **AÇÕES DO USUÁRIO:** | **PÓS-CONDIÇÕES** |
| - O sistema está acessível e a funcionalidade de cadastro de cliente está ativa. <br> | 1. O operador acessa a funcionalidade de cadastro de cliente. <br> 2. O operador preenche o campo "Nome/Razão Social". <br> 3. O operador preenche o campo "Data de Nascimento/Fundação". <br> 4. O operador escolhe se o cliente é uma pessoa física ou jurídica: <br> - Se o cliente é uma pessoa física, o campo CPF aparece. <br> - Se o cliente é uma pessoa jurídica, os campos CNPJ e Inscrição Estadual aparecem. <br> 5. O operador preenche os campos conforme a escolha: <br> - Para pessoa física, preenche o campo CPF. <br> - Para pessoa jurídica, preenche os campos CNPJ e Inscrição Estadual. <br> 6. O usuário revisa todas as informações preenchidas. <br> 7. O operador seleciona "SALVAR". | - O sistema exibe uma mensagem de sucesso confirmando o cadastro do cliente. <br> - O sistema armazena os dados do novo cliente na base de dados. <br> - O sistema atualiza a lista de clientes com o novo registro. |
| **CRITÉRIO DE SUCESSO** | | |
| 1. Validação: todos os campos obrigatórios foram preenchidos corretamente. <br> 2. Segurança: os campos a preencher foram fornecidos em branco ao iniciar o cadastro. <br> 3. Segurança: todos os dados sensíveis são criptografados antes de serem armazenados. <br> 4. Funcionalidade: a interface ajusta dinamicamente os campos exibidos conforme a escolha entre pessoa física e jurídica. <br> 5. Confirmação: uma mensagem de sucesso é exibida após a conclusão do cadastro. | | |


### Tabela de Decisão ‐ UC01
| Id Cenário | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|:---|:---|:---|:---|:---|:---|:---|:---|
| ID | Vale | Vale | Vale | Vale | Vale | Vale | Vale |
| Nome/ R. Soc.| Vale | Vale | Não Vale | Vale | Vale | Vale | Vale |
| Dt. Nasc/Fund| Vale  | Vale | Vale | Não Vale | Vale | Vale | Vale |
| Tipo de Pessoa | Fisica| Júridica | Fisica | Júridica | Fisica | Júridica |Júridica 
| CPF | Vale  | - | - | - | Não Vale | -| - |
| CNPJ | - | Vale | - | - | - | Não Vale | Vale 
| Insc.| - | Vale | - | - | - | Vale | Não Vale|
| Tecla | SALVAR  | SALVAR | SALVAR | SALVAR | SALVAR | SALVAR | SALVAR
| Pós-Condição | Cliente Cadastrado | Cliente Cadastrado | Exibir mensagem de erro: "Nome/Razão Social inválido"| Exibir mensagem de erro: "Data de Nascimento/Fundação inválida" | Exibir mensagem de erro: "CPF inválido" | Exibir mensagem de erro: "CNPJ inválido" | Exibir mensagem de erro: "Inscrição Estadual inválida"

## Roteiros

| Id Cenário | Roteiro de Teste |
|:---|:---|
| 1 |  1. Assegure que o sistema está acessível e a funcionalidade de cadastro de cliente está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de cadastro de cliente. <br> 3. Preencher os campos: <br> - Nome/Razão Social: Valor Válido <br> - Data de Nascimento/Fundação: Valor Válido <br> - Tipo de Pessoa: Física <br> - CPF: Valor Válido <br> 4. Clique no botão "SALVAR". <br> 5. Verificar se o sistema exibe uma mensagem de sucesso confirmando o cadastro do cliente.|
| 2 | 1. Assegure que o sistema está acessível e a funcionalidade de cadastro de cliente está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de cadastro de cliente. <br> 3. Preencher os campos: <br> - Nome/Razão Social: Valor Válido <br> - Data de Nascimento/Fundação: Valor Válido <br> - Tipo de Pessoa: Jurídica <br> - CNPJ: Valor Válido <br> - Inscrição Estadual: Valor Válido <br> 4. Clique no botão "SALVAR". <br> 5. Verificar se o sistema exibe uma mensagem de sucesso confirmando o cadastro do cliente.|
| 3 | 1. Assegure que o sistema está acessível e a funcionalidade de cadastro de cliente está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de cadastro de cliente. <br> 3. Preencher os campos: <br> - Nome/Razão Social: Valor Inválido <br> - Data de Nascimento/Fundação: Valor Válido <br> - Tipo de Pessoa: Física <br> - CPF: Valor Válido <br> 4. Clique no botão "SALVAR". <br> 5. Verificar se o sistema exibe a mensagem de erro: "Nome/Razão Social inválido". |
| 4 | 1. Assegure que o sistema está acessível e a funcionalidade de cadastro de cliente está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de cadastro de cliente. <br> 3. Preencher os campos: <br> - Nome/Razão Social: Valor Válido <br> - Data de Nascimento/Fundação: Valor Inválido <br> - Tipo de Pessoa: Jurídica <br> - CNPJ: Valor Válido <br> - Inscrição Estadual: Valor Válido <br> 4. Clique no botão "SALVAR". <br> 5. Verificar se o sistema exibe a mensagem de erro: "Data de Nascimento/Fundação inválida". |
| 5 | 1. Assegure que o sistema está acessível e a funcionalidade de cadastro de cliente está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de cadastro de cliente. <br> 3. Preencher os campos: <br> - Nome/Razão Social: Valor Válido <br> - Data de Nascimento/Fundação: Valor Válido <br> - Tipo de Pessoa: Física <br> - CPF: Valor Inválido <br> 4. Clique no botão "SALVAR". <br> 5. Verificar se o sistema exibe a mensagem de erro: "CPF inválido". |
| 6 | 1. Assegure que o sistema está acessível e a funcionalidade de cadastro de cliente está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de cadastro de cliente. <br> 3. Preencher os campos: <br> - Nome/Razão Social: Valor Válido <br> - Data de Nascimento/Fundação: Valor Válido <br> - Tipo de Pessoa: Jurídica <br> - CNPJ: Valor Inválido <br> - Inscrição Estadual: Valor Válido <br> 4. Clique no botão "SALVAR". <br> 5. Verificar se o sistema exibe a mensagem de erro: "CNPJ inválido". |
| 7 | 1. Assegure que o sistema está acessível e a funcionalidade de cadastro de cliente está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de cadastro de cliente. <br> 3. Preencher os campos: <br> - Nome/Razão Social: Valor Válido <br> - Data de Nascimento/Fundação: Valor Válido <br> - Tipo de Pessoa: Jurídica <br> - CNPJ: Valor Válido <br> - Inscrição Estadual: Valor Inválido <br> 4. Clique no botão "SALVAR". <br> 5. Verificar se o sistema exibe a mensagem de erro: "Inscrição Estadual inválida".|

