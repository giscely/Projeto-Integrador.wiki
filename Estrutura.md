# Projeto Backend XpENEM

A plataforma deve funcionar em desktops, tablets e smartphones com interface totalmente responsiva.  
Compatibilidade com principais navegadores web (Chrome, Firefox, Safari, Edge).

---

## Listagem de Rotas e Entidades

### Entidades
- Usuário  
- Quiz (Questão / Alternativa / Resposta)  
- Troféu  
- Estatísticas do Usuário  

---

### Rotas da API

#### Usuários (/users)
- **POST /users** → Criar novo usuário  
- **GET /users/{id}** → Consultar usuário específico  
- **PUT /users/{id}** → Atualizar dados do usuário  
- **POST /login** → Autenticação de usuário  
- **POST /logout** → Encerrar sessão  

#### Questões (/questions)
- **POST /questions** → Cadastrar questão (admin)  
- **GET /questions** → Listar questões com filtros (ano, disciplina, dificuldade)  
- **PUT /questions/{id}** → Editar questão (admin)  
- **DELETE /questions/{id}** → Excluir questão (admin)  

#### Quiz (/quiz)
- **POST /quiz/** → Escolher quiz  
- **GET /quiz** → Listar quizzes  
- **GET /quiz/{id}** → Quiz específico  

#### Troféus (/trofeus)
- **POST /troféus** → Adicionar novo troféu  
- **GET /trophies** → Listar troféus do usuário  

#### Estatísticas (/relatorio)
- **GET /relatorio/user/{id}** → Relatório detalhado do desempenho do usuário  
- **GET /relatorio/user/{id}/materia{disciplina}** → Estatísticas por disciplina  
