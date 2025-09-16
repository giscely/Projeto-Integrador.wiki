# Listagem de Rotas e Entidades - Projeto Backend XpENEM

Este documento apresenta as rotas de API e entidades inicialmente previstas para o backend da plataforma **XpENEM**, desenvolvida com **FastAPI** e **SQLModel**.  

---

## 1. Entidades
- **User** → Usuário do sistema  
- **Question** → Questão cadastrada  
- **AnswerOption** → Alternativa de resposta de uma questão  
- **QuizSession** → Sessão de quiz iniciada por um usuário  
- **Attempt** → Tentativa de resposta a uma questão  
- **Trophy** → Troféu disponível no sistema  
- **UserTrophy** → Relação de troféus conquistados por usuário  
- **UserSubjectStat** → Estatísticas de desempenho por disciplina  
- **AdminAudit** → Registros de auditoria administrativa  

---

## 2. Rotas da API (Endpoints)

### 2.1 Usuários (`/users`)
- `POST /users` → Criar novo usuário  
- `GET /users` → Listar todos os usuários (admin)  
- `GET /users/{id}` → Consultar usuário específico  
- `PUT /users/{id}` → Atualizar dados do usuário  
- `DELETE /users/{id}` → Excluir usuário (admin)  
- `POST /login` → Autenticação de usuário (token JWT)  
- `POST /logout` → Encerrar sessão  

### 2.2 Questões (`/questions`)
- `POST /questions` → Cadastrar questão (admin)  
- `GET /questions` → Listar questões com filtros (ano, disciplina, dificuldade)  
- `GET /questions/{id}` → Consultar questão específica  
- `PUT /questions/{id}` → Editar questão (admin)  
- `DELETE /questions/{id}` → Excluir questão (admin)  

### 2.3 Sessões de Quiz (`/sessions`)
- `POST /sessions` → Criar nova sessão de quiz  
- `GET /sessions` → Listar sessões do usuário  
- `GET /sessions/{id}` → Consultar sessão específica  
- `PUT /sessions/{id}/end` → Encerrar sessão de quiz  

### 2.4 Tentativas (`/attempts`)
- `POST /attempts` → Registrar tentativa (resposta a uma questão)  
- `GET /attempts` → Listar tentativas do usuário  
- `GET /attempts/{id}` → Consultar tentativa específica  

### 2.5 Troféus (`/trophies`)
- `POST /trophies` → Criar novo troféu (admin)  
- `GET /trophies` → Listar troféus disponíveis  
- `GET /trophies/{id}` → Consultar troféu específico  
- `PUT /trophies/{id}` → Editar troféu (admin)  
- `DELETE /trophies/{id}` → Excluir troféu (admin)  

### 2.6 Troféus do Usuário (`/user-trophies`)
- `GET /user-trophies` → Listar troféus conquistados pelo usuário  
- `POST /user-trophies/{trophy_id}` → Atribuir troféu a usuário (admin)  

### 2.7 Estatísticas (`/stats`)
- `GET /stats/user/{id}` → Relatório detalhado do desempenho do usuário  
- `GET /stats/user/{id}/subject/{area}` → Estatísticas por disciplina  
- `GET /stats/ranking` → Ranking geral e por área de conhecimento  

### 2.8 Auditoria (`/audit`)
- `GET /audit` → Listar logs de auditoria (admin)  

---
