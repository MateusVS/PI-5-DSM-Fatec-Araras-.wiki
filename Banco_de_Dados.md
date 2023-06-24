
![diagrama_UML](https://github.com/MateusVS/PI-5-DSM-Fatec-Araras-/assets/56054345/5178c2f7-e740-4f8c-b85d-ecc245ecfbf6)
 O Supabase foi escolhido como o banco de dados para o nosso aplicativo devido a uma série de vantagens significativas. Sua interface intuitiva e fácil de usar, juntamente com sua escalabilidade e arquitetura moderna baseada em tecnologias como PostgreSQL e Realtime, garantem uma experiência de desenvolvimento eficiente e a capacidade de lidar com o crescimento do aplicativo.<br> Além disso, o Supabase oferece recursos avançados de segurança, integrações flexíveis com outras ferramentas e serviços, e uma relação custo-benefício favorável, com um plano gratuito e opções pagas acessíveis. Esses aspectos combinados tornam o Supabase a escolha ideal para o banco de dados do nosso aplicativo, garantindo simplicidade, escalabilidade, segurança e eficiência em sua operação.

# Modelagem  e tabelas
<br>

O banco de dados do aplicativo pode ser resumido em 7 tabelas:

**1. Usuários**: A tabela de usuários armazena as informações dos usuários registrados no aplicativo, como nome, endereço de e-mail, senha criptografada e outros detalhes relevantes. Essa tabela serve como a entidade principal para identificar e autenticar os usuários.

**2. Posts:** A tabela de posts contém as informações relacionadas aos posts criados pelos usuários. Cada post é associado a um usuário específico por meio de uma chave estrangeira que faz referência à tabela de usuários. Dessa forma, é estabelecida uma relação de um-para-muitos entre os usuários (um usuário pode ter vários posts) e os posts (um post pertence a apenas um usuário).
![diagrama_UML](https://github.com/MateusVS/PI-5-DSM-Fatec-Araras-/assets/56054345/ce1b2493-12f0-480d-8c5a-e492a93ea1f4)

**3. Comentários:** A tabela de comentários armazena os comentários feitos pelos usuários em relação a um determinado post. Cada comentário está associado a um usuário e a um post específico por meio de chaves estrangeiras. Essa relação estabelece uma associação de um-para-muitos entre os usuários (um usuário pode fazer vários comentários) e os posts (um post pode ter vários comentários).

**4. Likes de Posts:** A tabela de likes de posts registra os likes atribuídos pelos usuários a posts específicos. Cada registro nessa tabela está associado a um usuário e a um post por meio de chaves estrangeiras. Essa relação estabelece uma associação de muitos-para-muitos entre os usuários (um usuário pode dar likes em vários posts) e os posts (um post pode receber likes de vários usuários).

**5. Likes de Comentários:** A tabela de likes de comentários registra os likes atribuídos pelos usuários a comentários específicos. Cada registro nessa tabela está associado a um usuário e a um comentário por meio de chaves estrangeiras. Essa relação estabelece uma associação de muitos-para-muitos entre os usuários (um usuário pode dar likes em vários comentários) e os comentários (um comentário pode receber likes de vários usuários).

**6. Mídia de Posts:** A tabela de mídia de posts armazena informações sobre mídia (como imagens, vídeos etc.) associada a um post específico. Cada registro nessa tabela está vinculado a um post por meio de uma chave estrangeira. Essa tabela permite que os usuários adicionem mídia aos seus posts.

**7. Categorias:** A tabela de categorias armazena informações sobre as categorias às quais um post pode pertencer, como "infraestrutura", "meio ambiente", "serviços públicos" etc. Cada post pode ser associado a uma ou várias categorias por meio de uma tabela intermediária que estabelece uma relação de muitos-para-muitos entre os posts e as categorias.

Essa estrutura de tabelas e suas relações são essenciais para o funcionamento correto do aplicativo, permitindo que os usuários criem posts, façam comentários, atribuam likes a posts e comentários, adicionem mídia aos posts e classifiquem os posts em diferentes categorias. Essas informações ajudam a definir a estrutura de dados do aplicativo e fornecem uma base sólida para o desenvolvimento e gerenciamento dos dados no banco de dados.