<p> O Supabase foi escolhido como o banco de dados para o nosso aplicativo devido a uma série de vantagens significativas. Sua interface intuitiva e fácil de usar, juntamente com sua escalabilidade e arquitetura moderna baseada em tecnologias como PostgreSQL e Realtime, garantem uma experiência de desenvolvimento eficiente e a capacidade de lidar com o crescimento do aplicativo.<br> Além disso, o Supabase oferece recursos avançados de segurança, integrações flexíveis com outras ferramentas e serviços, e uma relação custo-benefício favorável, com um plano gratuito e opções pagas acessíveis. Esses aspectos combinados tornam o Supabase a escolha ideal para o banco de dados do nosso aplicativo, garantindo simplicidade, escalabilidade, segurança e eficiência em sua operação.</p><br>
** Modelagem  e tabelas**
O banco de dados do app pode ser resumido em 3 tabelas
**Usuários:**
A tabela de usuários armazena as informações dos usuários registrados no aplicativo, como nome, endereço de e-mail, senha criptografada e outros detalhes relevantes. Essa tabela serve como a entidade principal para identificar e autenticar os usuários.

** Posts**
A tabela de posts contém as informações relacionadas aos posts criados pelos usuários. Cada post é associado a um usuário específico por meio de uma chave estrangeira que faz referência à tabela de usuários. Dessa forma, é estabelecida uma relação de um-para-muitos entre os usuários (um usuário pode ter vários posts) e os posts (um post pertence a apenas um usuário).

** Categoria de Post**
A tabela de categoria de post é responsável por armazenar as categorias às quais um post pode pertencer, como "infraestrutura", "meio ambiente", "serviços públicos" etc. Cada post pode ser associado a uma única categoria por meio de uma chave estrangeira que faz referência à tabela de categoria de post. Essa relação estabelece uma associação de um-para-muitos entre as categorias (uma categoria pode ter vários posts) e os posts (um post pertence a apenas uma categoria).

Essa estrutura de tabelas e suas relações são essenciais para o funcionamento correto do aplicativo, permitindo que os usuários criem posts associados a eles e os classifiquem em diferentes categorias. Essas informações ajudam a definir a estrutura de dados do aplicativo e fornecem uma base sólida para o desenvolvimento e gerenciamento dos dados no banco de dados.







Regenerate response
![UML](https://github.com/MateusVS/PI-5-DSM-Fatec-Araras-/assets/56054345/86aaab63-c7dd-4c6c-940b-f93e1a72934f)
