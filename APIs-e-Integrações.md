O **PetID** utiliza o **Supabase** como backend, que por sua vez integra o **GraphQL** para comunicação entre as partes do sistema.

### Supabase

O **Supabase** é uma plataforma open-source que fornece:

- **Banco de dados PostgreSQL** 
- **Autenticação de usuários**
- **Armazenamento de arquivos**
- **Funções em tempo real**

Esses recursos ajudam a manter a infraestrutura do PetID simples e escalável.

### GraphQL

O **GraphQL** é utilizado para comunicação eficiente entre o frontend e o Supabase. Ele permite:

- Consultas flexíveis e precisas, buscando exatamente os dados necessários
- Redução de latência ao evitar múltiplas requisições REST
- Facilidade na integração com o Supabase para operações de CRUD

### Fluxo de Dados

O fluxo de dados no PetID é simples: o frontend faz consultas ou mutações via **GraphQL**, que interage com o banco de dados no Supabase, retornando ou modificando os dados conforme necessário.

Esse setup proporciona uma estrutura ágil, escalável e eficiente, otimizada tanto para desenvolvedores quanto para usuários finais.

