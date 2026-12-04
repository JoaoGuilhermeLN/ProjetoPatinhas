# 🐾 Patinhas — Centro de Adoção Animal

## Sobre o projeto

O Patinhas é um sistema desktop desenvolvido para auxiliar no gerenciamento de um centro de adoção animal. Seu objetivo é facilitar o cadastro e a administração de animais, o gerenciamento de clientes e funcionários e o acompanhamento das solicitações de adoção.

O sistema busca organizar o processo de adoção, permitindo que clientes visualizem os animais disponíveis e enviem solicitações, enquanto funcionários realizam o gerenciamento e a aprovação dessas solicitações.

## Funcionalidades

- Cadastro e consulta de animais.
- Exibição de fotos dos animais.
- Cadastro de clientes e funcionários.
- Autenticação de usuários.
- Atualização e exclusão de registros.
- Solicitação e acompanhamento de adoções.
- Aprovação e recusa de solicitações.
- Relatórios administrativos.

## Tecnologias utilizadas

- **Java:** desenvolvimento da aplicação.
- **Java Swing:** construção da interface gráfica.
- **MySQL:** gerenciamento do banco de dados.
- **JDBC:** comunicação entre Java e MySQL.
- **NetBeans:** ambiente de desenvolvimento.

## Estrutura do projeto

- `model`: classes que representam as entidades do sistema.
- `dao`: operações de comunicação com o banco de dados.
- `service`: regras de negócio.
- `conexao`: configuração da conexão com o MySQL.
- `telas`: interfaces gráficas da aplicação.
- `fotos`: imagens utilizadas no cadastro dos animais.
- `documentacao`: relatório e arquivos de documentação.

## Como executar o projeto

1. Instale o JDK e o MySQL.
2. Execute o script `banco_patinhas.sql` para criar o banco de dados.
3. Copie o arquivo `config.properties.example` e renomeie a cópia para `config.properties`.
4. Configure o usuário e a senha do seu MySQL.
5. Abra o projeto no NetBeans.
6. Verifique se o driver JDBC está configurado.
7. Execute a aplicação.

## Documentação

O relatório técnico do projeto está disponível na pasta `documentacao`.

## Desenvolvimento acadêmico

Projeto desenvolvido como atividade acadêmica do curso Técnico Integrado em Informática do Instituto Federal de Alagoas (IFAL), Campus Arapiraca.

**Projeto Patinhas — Centro de Adoção Animal.**
