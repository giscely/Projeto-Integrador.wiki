# Projeto-Integrador
Projeto final do 4º ano
> **Componentes:** Eduardo Lucas, Evelyn Giscely, Marcella Pereira, Poliana Santos e Ylanne Késsia

# CriticaCine - Plataforma de Críticas de Filmes


## Descrição do Projeto
O CriticaCine é uma plataforma digital dedicada a cinéfilos que permite avaliar filmes, escrever críticas detalhadas, atribuir notas, comentar sobre produções, criar listas personalizadas e descobrir novos filmes através de recomendações baseadas nas opiniões da comunidade, oferecendo um ambiente interativo e visual para discussão e análise cinematográfica.

## Papéis e Funções

### Administrador
O administrador é responsável por manter a plataforma organizada, segura e funcional. Suas funções incluem gerenciar o cadastro e o banco de dados de filmes, administrar contas de usuários (incluindo banimentos e verificações), garantir a integridade do sistema de avaliações e, além disso, ele pode gerar relatórios de uso e engajamento para acompanhar o desempenho da comunidade.

### Cliente/Usuário
O cliente, ou usuário, é o protagonista da interação na plataforma. Ele pode avaliar filmes com notas e estrelas, escrever críticas detalhadas, comentar nas avaliações de outros membros e criar listas temáticas personalizadas para compartilhar com a comunidade. Também pode seguir outros usuários para acompanhar suas recomendações e descobrir novos títulos por meio do sistema de sugestões, tornando sua experiência mais personalizada.

## Objetivo do Projeto
Criar uma comunidade digital interativa onde cinéfilos podem compartilhar opiniões, descobrir novos filmes e participar de discussões cinematográficas através de um sistema completo de avaliações e recomendações.

## Público-Alvo
Cinéfilos de todas as idades, especialmente jovens e adultos que consomem filmes regularmente, buscam recomendações personalizadas e valorizam a troca de opiniões sobre produções cinematográficas.

## Requisitos Funcionais

### Admin/Gerente

#### Gerenciar Catálogo de Filmes
- **Cadastrar Filme**: O administrador pode adicionar novos filmes ao catálogo com informações completas (título, sinopse, gênero, ano, diretor, elenco, duração).
- **Consultar Filmes**: O administrador pode visualizar e pesquisar todos os filmes cadastrados na plataforma.
- **Editar Filme**: O administrador pode modificar informações de filmes já cadastrados no sistema.
- **Excluir Filme**: O administrador pode remover filmes do catálogo da plataforma.

#### Gerenciar Usuários
- **Consultar Usuários**: O administrador pode visualizar informações e atividades de todos os usuários cadastrados.
- **Banir Usuário**: O administrador pode banir permanentemente usuários que cometam infrações graves.

#### Monitorar Sistema
- **Visualizar Relatórios**: O administrador pode acessar relatórios de atividade, engajamento e estatísticas da plataforma.
- **Consultar Logs**: O administrador pode verificar logs de erro, acesso e atividades do sistema.

### Cliente/Usuário

#### Gerenciar Conta e Perfil
- **Cadastrar Conta**: O usuário pode criar uma nova conta na plataforma com informações básicas (nome, email, senha).
- **Fazer Login/Logout**: O usuário pode acessar sua conta através de email e senha, bem como deslogar na plataforma.
- **Gerenciar Perfil**: O usuário pode editar suas informações pessoais, foto de perfil e preferências.

#### Buscar e Descobrir Filmes
- **Buscar Filmes**: O usuário pode pesquisar filmes por título, gênero, ano, diretor ou ator.
- **Filtrar Resultados**: O usuário pode aplicar filtros e ordenar resultados de busca por relevância, nota ou data.

#### Avaliar e Criticar
- **Avaliar Filme**: O usuário pode atribuir nota de 1 a 5 estrelas para filmes assistidos.
- **Escrever Crítica**: O usuário pode criar críticas textuais detalhadas sobre filmes.
- **Editar Crítica**: O usuário pode modificar suas próprias críticas já publicadas.
- **Excluir Crítica**: O usuário pode remover suas próprias críticas da plataforma.

#### Interagir Socialmente
- **Comentar**: O usuário pode comentar as críticas de outros usuários.
- **Curtir Conteúdo**: O usuário pode curtir ou descurtir críticas e comentários.
- **Seguir Usuários**: O usuário pode seguir outros usuários para acompanhar suas atividades.
- **Deixar de Seguir**: O usuário pode parar de seguir usuários anteriormente seguidos.
- **Visualizar Feed**: O usuário pode acompanhar um feed personalizado com atividades dos usuários seguidos.

#### Organizar Listas de Filmes
- **Criar Lista**: O usuário pode criar listas personalizadas de filmes com temas específicos.
- **Editar Lista**: O usuário pode modificar listas já criadas (adicionar/remover filmes, alterar título).
- **Excluir Lista**: O usuário pode remover listas que criou.

## Requisitos Não Funcionais

### 1. Desempenho
- O sistema deve ter um tempo de resposta inferior a 3 segundos para carregamento de páginas e busca de filmes, assegurando que os usuários não aguardem longamente.
- O carregamento de imagens de capas de filmes deve ser otimizado para uma experiência fluida.

### 2. Usabilidade
- O sistema deve ter uma interface amigável e intuitiva, facilitando o uso por administradores e usuários, mesmo para aqueles com pouca familiaridade com tecnologia.
- A navegação deve seguir padrões modernos de design e ser acessível para cinéfilos de todas as idades.

### 3. Segurança
- O sistema deve garantir que apenas administradores autenticados possam realizar operações de cadastro e edição de filmes e dados sensíveis.
- Os dados pessoais dos usuários devem ser armazenados de forma segura, com criptografia onde necessário.
- Implementação de proteção contra spam, contas falsas e conteúdo malicioso.

### 4. Escalabilidade
- O sistema deve ser capaz de suportar um aumento no número de usuários e dados sem comprometer o desempenho, permitindo a inclusão de novos usuários.
- A arquitetura deve suportar crescimento na base de filmes e críticas sem degradação da performance.

### 5. Compatibilidade
- O sistema deve ser acessível em diferentes dispositivos e navegadores, garantindo que funcione corretamente em desktops, tablets e smartphones.
- Interface totalmente responsiva que se adapta a diferentes tamanhos de tela.