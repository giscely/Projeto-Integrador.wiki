# Projeto-Integrador
Projeto final do 4º ano
> Componentes: Eduardo Lucas, Evelyn Giscely, Marcella Pereira, Poliana Santos e Ylanne Késsia
# XpENEM - Plataforma de Quiz ENEM

## Descrição do Projeto
O **XpENEM** é uma plataforma gamificada de estudos para o ENEM que oferece questões das principais áreas do conhecimento (*Matemática, Biologia, Filosofia, História, Geografia, Química, Física, Literatura, Gramática e Redação*).  

A plataforma permite que estudantes pratiquem através de quizzes interativos, acumulem pontos/XP, conquistem troféus e acompanhem seu progresso através de relatórios detalhados de desempenho, criando um ambiente motivador e eficiente para a preparação do exame.

---

## Papéis e Funções

### Administrador
O administrador é responsável por manter a qualidade e organização da plataforma.  
Funções:
- Gerenciar o banco de questões do ENEM.
- Administrar contas de usuários.
- Monitorar o sistema de pontuação e troféus.
- Gerar relatórios de engajamento para acompanhar o desempenho dos estudantes.

### Usuário/Estudante
O usuário é o protagonista da experiência de aprendizado.  
Funções:
- Responder questões das diferentes áreas do ENEM.
- Acumular pontos/XP baseados em acertos e velocidade de resposta.
- Conquistar troféus por marcos de aprendizado.
- Visualizar relatórios detalhados de desempenho.
- Acessar a plataforma logado ou como visitante.

---

## Objetivo do Projeto
Criar uma plataforma gamificada e interativa que torne a preparação para o ENEM mais engajante e eficiente, oferecendo aos estudantes uma forma dinâmica de praticar, aprender e acompanhar seu progresso através de mecânicas de jogos.

---

## Público-Alvo
Estudantes do ensino médio e vestibulandos que se preparam para o ENEM, especialmente jovens que valorizam experiências gamificadas e buscam métodos interativos e motivadores para estudar.

---

## Requisitos Funcionais

### Admin/Gerente

#### Gerenciar Banco de Questões
- **Cadastrar Questão**: adicionar novas questões (enunciado, alternativas, resposta correta, área, dificuldade, ano do ENEM).
- **Consultar Questões**: visualizar e pesquisar questões por área, ano ou dificuldade.
- **Editar Questão**: modificar questões cadastradas.
- **Excluir Questão**: remover questões do banco de dados.

#### Gerenciar Usuários
- **Consultar Usuários**: visualizar informações e estatísticas de todos os usuários.
- **Banir Usuário**: banir usuários que violem as regras.

#### Monitorar Sistema
- **Visualizar Relatórios**: acessar relatórios de engajamento, desempenho e estatísticas.
- **Gerenciar Troféus**: criar, editar ou remover troféus e conquistas.

---

### Usuário/Estudante

#### Gerenciar Conta e Perfil
- **Cadastrar Conta**: criar uma conta com nome, email e senha.
- **Fazer Login/Logout**: acessar e sair da conta.
- **Acesso sem Login**: experimentar a plataforma em modo limitado.
- **Gerenciar Perfil**: editar informações pessoais e preferências.

#### Estudar e Praticar
- **Responder Questões**: responder quizzes interativos.
- **Filtrar por Área**: estudar questões específicas por matéria.
- **Modo Cronometrado**: praticar com limite de tempo simulando o ENEM.

#### Sistema de Gamificação
- **Ganhar Pontos/XP**: acumular pontos por acertos, velocidade e sequência.
- **Conquistar Troféus**: desbloquear conquistas por marcos de estudo.
- **Visualizar Ranking**: consultar rankings gerais e por área.

#### Acompanhar Progresso
- **Relatório de Desempenho**: estatísticas detalhadas de acertos e erros.
- **Histórico de Tempo**: tempo gasto em cada questão e evolução.
- **Gráficos de Progresso**: visualização gráfica da evolução.

---

## Requisitos Não Funcionais

1. **Desempenho**  
   - Tempo de resposta inferior a 2 segundos.  
   - Carregamento otimizado de imagens e gráficos.  

2. **Usabilidade**  
   - Interface com paleta de cores (*verde, azul, amarelo, vermelho e branco*).  
   - Design intuitivo e gamificado.  
   - Navegação responsiva e acessível em diferentes dispositivos.  

3. **Segurança**  
   - Proteção de dados com criptografia.  
   - Apenas administradores autenticados podem gerenciar questões e usuários.  
   - Implementação de proteção contra trapaças no sistema de pontuação.  

4. **Escalabilidade**  
   - Suporte a crescimento de usuários simultâneos sem perda de performance.  
   - Expansão do banco de questões sem degradação do sistema.  

5. **Compatibilidade**  
   - Funcionamento em desktops, tablets e smartphones (responsivo).  
   - Compatibilidade com navegadores: *Chrome, Firefox, Safari, Edge*.  
