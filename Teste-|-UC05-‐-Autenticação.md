### Caso de Teste ‐ UC05
| IDENTIFICADOR DO CASO DE TESTE:  | Autenticar| |
|:---|:---|:---|
| **DESCRIÇÃO** | O operador se autentica no sistema. | |
| **PRÉ-CONDIÇÕES:** | **AÇÕES DO USUÁRIO:** | **PÓS-CONDIÇÕES** |
| - O operador deve ter credenciais válidas no sistema. <br> | 1. O operador insere suas credenciais no sistema. <br> 2. O sistema valida as credenciais do operador. <br> | - O sistema concede acesso ao operador para as suas funcionalidades. |
| **CRITÉRIO DE SUCESSO** | | |
| 1. Validação: As credenciais do operador foram inseridas corretamente. <br> 2. Autenticação: O sistema valida as credenciais do operador. <br> 3. Acesso: O operador tem acesso às funcionalidades do sistema. <br> 3. Fluxo Alternativo: Em caso de credenciais inválidas, o sistema notifica que as credenciais são inválidas e retorna ao passo 1. | | |


### Tabela de Decisão ‐ UC05
| Id Cenário | 1 | 2 | 3 | 4 |
|:---|:---|:---|:---|:---|
|Login|	Vale | Não Vale | Vale | Não Vale |
|Senha|	Vale | Vale | Não Vale | Não Vale |
|Tecla|	OK | OK | OK | OK |
|Pós-Condição|	Acesso concedido|	Exibir mensagem de erro: "Login inválido "|	Exibir mensagem de erro: "Senha inválida"|	Exibir mensagem de erro: "Login/Senha inválida"|

| Id Cenário | Roteiro de Teste |
|:---|:---|
| 1 |  1. Assegure que o operador possui credenciais válidas no sistema e a funcionalidade de autenticação está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de autenticação. <br> 3. Inserir login e senha corretos. <br> 4. Clique no botão "OK". <br> 5. Verificar se o sistema concede acesso ao operador para as suas funcionalidades.
| 2 | 1. Assegure que a funcionalidade de autenticação está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de autenticação. <br> 3. Inserir login incorreto e senha correta. <br> 4. Clique no botão "OK". <br> 5. Verificar se o sistema exibe a mensagem de erro: "login inválido".
| 3 | 1. Assegure que a funcionalidade de autenticação está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de autenticação. <br> 3. Inserir login correto e senha incorreta. <br> 4. Clique no botão "OK". <br> 5. Verificar se o sistema exibe a mensagem de erro: "Senha inválida".
| 4 | 1. Assegure que a funcionalidade de autenticação está ativa. <br> 2. Usando o sistema de teste, acessar a funcionalidade de autenticação. <br> 3. Inserir login e senha incorretos. <br> 4. Clique no botão "OK". <br> 5. Verificar se o sistema exibe a mensagem de erro: "Login/Senha inválida".
