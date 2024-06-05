> [!WARNING]
> Utilizamos durante o desenvolvimento do projeto um servidor remoto de banco MySQL para que todos membros do grupo pudessem usufruir dos mesmos dados. Notamos que, em algumas interações, a conexão com o banco falhava gerando o erro "_java.sql.SQLNonTransientConnectionException: Public Key Retrieval is not allowedException in thread "AWT-EventQueue-0" java.lang.NullPointerException_" e sendo necessário executar o comando principal novamente. Portanto, caso a avaliação seja feita de maneira individual e local, recomendamos que a conexão no arquivo [Conexão com Banco de Dados](https://github.com/lucaskraus/projetocc8850/blob/main/src/main/java/com/cc8850/projeto/Model/DAO/DAOConexaoDB.java) seja trocada por uma conexão local para maior proveito e sem eventuais erros.

Para testar a aplicação de maneira local, execute o seguinte comando:

```
java -jar target/projeto-1.0-SNAPSHOT-jar-with-dependencies.jar
```

A aplicação possui usuários previamente cadastrados no banco de dados que podem ser usados para realizar as interações na interface. Exemplos abaixo:

| Usuário  | Senha  | Privilégio |
|---|---| ---|
| christian | teste | Administrador |
| paulo  | teste | Operador |




