# Relatório Individual: João Pedro Buhler

## Projeto: Sellf

Após a primeira etapa do projeto, continuei desenvolvendo novas funcionalidades no backend e na integração com o frontend. Implementei o fluxo de redefinição de senha pelo administrador, a desativação de usuários, o cadastro de produtos com várias imagens e a migração do banco de dados MySQL para o Supabase.

No painel administrativo, o administrador pode forçar a troca de senha de um usuário, que então define uma nova senha no próximo login, sem precisar informar a anterior. Também substituí a exclusão de usuários pela desativação lógica, que altera o status da conta para inativo e preserva o histórico no banco de dados.

No módulo de produtos, implementei a criação automática de loja para o vendedor no primeiro anúncio e as rotas de listagem e detalhamento de produtos. Também fiz o upload de múltiplas imagens com armazenamento no Supabase Storage, a exibição das fotos em galeria na página do anúncio e o contato com o vendedor por WhatsApp, a partir do telefone cadastrado. Na página inicial, adicionei uma barra de pesquisa que filtra os produtos por título e cidade.

Na migração para o Supabase, adaptei o servidor para usar o cliente `@supabase/supabase-js`. Criei o script SQL de migração para PostgreSQL e configurei o bucket de imagens. Também criei uma função que reutiliza localizações já existentes, evitando registros duplicados na tabela `localizacao`.

## Conhecimentos Adquiridos

Durante essa etapa, aprimorei meus conhecimentos em:

* Migração de banco de dados entre MySQL e PostgreSQL;
* Uso do Supabase (banco de dados, Storage e Row Level Security);
* Upload de arquivos com Multer e armazenamento em nuvem;
* Controle de acesso por tipo de usuário com JWT e cookies httpOnly;
* Desativação lógica de registros (soft delete);
* Integração entre frontend React e backend usando parâmetros de URL e FormData.

## Dificuldades Encontradas

As principais dificuldades foram o erro de Row Level Security ao inserir dados no Supabase, as diferenças de tipos entre MySQL e PostgreSQL (como `tinyint` e `boolean`) e o salvamento das imagens, que inicialmente não aparecia na tela inicial. Outra dificuldade foi o crescimento de registros duplicados de localização.

## Considerações Finais

Essa etapa me permitiu aplicar conceitos de segurança, armazenamento em nuvem e organização de dados em um projeto real. Consolidei meus conhecimentos em backend e aprendi a diagnosticar problemas de integração entre as diferentes camadas da aplicação.