# Cronograma de Desenvolvimento - Domus

## Estado Atual do Projeto

**Data:** 03/12/2026  
**Branch Atual:** `feature/estrutura`  
**Commits realizados:** 3 (na branch feature/estrutura)

### O Que Foi Concluído

1. **README.md** - Documentação CIESA completa (Partes 1, 2 e Etapa 2)
2. **PLANO.md** - Plano de projeto com estimativas, custos, riscos e aquisições
3. **Diagramas C4** - Níveis 1-3 em Mermaid (Contexto, Contêineres, Componentes)
4. **ADRs** - 3 Arquitetural Decision Records definidos:
   - ADR-001: Cliente Web vs Aplicativo Nativo (escolhido Web Responsivo)
   - ADR-002: PostgreSQL vs NoSQL (escolhido PostgreSQL)
   - ADR-003: AWS vs Servidor Próprio (proposta - AWS recomendada)
5. **Estrutura de Pastas**
   - `src/` com subpastas: routes, controllers, models, middleware, utils
   - `public/styles/` - para assets frontend
6. **Package Dependencies**
   - express, pg, redis, bcryptjs, jsonwebtoken, cors, helmet, morgan
7. **.gitignore** - criado para excluir node_modules e pastas de build

### Ramo Git Atual

```
feature/estrutura (à frente de origin/feature/estrutura por 1 commit)
  └── .gitignore (adicionado recentemente)
```

---

## Próximos Passos / Roadmap

### Fase 1: Configuração Inicial (Já Concluída)
- [x] Setup do projeto com Node.js e Express
- [x] Instalação de dependências (express, pg, redis, bcryptjs, jsonwebtoken)
- [x] Criação de estrutura de pastas src/{routes,controllers,models,middleware,utils}
- [x] Diagramas C4 e ADRs documentados
- [x] .gitignore configurado

### Fase 2: Implementação dos Requisitos Funcionais (RF01-RF10)

#### RF01: Cadastro de Unidade (PRIORIDADE ALTA)
- [ ] Criar modelo `src/models/unitModel.js` - lógica de banco de dados
- [ ] Criar rota `src/routes/unitRoutes.js` - endpoints HTTP
- [ ] Criar controller `src/controllers/unitController.js` - controlador de negócio
- [ ] Tabelas PostgreSQL: `unidades`, `usuarios`, `condomnios`
- [ ] Testar endpoint POST /api/units

#### RF02: Autorização de Visitante (PRIORIDADE ALTA)
- [ ] Criar modelo `src/models/visitorModel.js`
- [ ] Criar rota `src/routes/visitorRoutes.js`
- [ ] Criar controller `src/controllers/visitorController.js`
- [ ] Tabelas PostgreSQL: `visitas`
- [ ] Implementar validação de dados de entrada

#### RF03: Publicação de Comunicados (PRIORIDADE ALTA)
- [ ] Criar modelo `src/models/communicatedModel.js`
- [ ] Criar rota `src/routes/communicatedRoutes.js`
- [ ] Criar controller `src/controllers/communicatedController.js`
- [ ] Tabelas PostgreSQL: `comunicados`
- [ ] Implementar controle de público-alvo e data de expiração

#### RF04: Registro de Encomendas (PRIORIDADE ALTA)
- [ ] Criar modelo `src/models/encomendaModel.js`
- [ ] Criar rota `src/routes/encomendaRoutes.js`
- [ ] Criar controller `src/controllers/encomendaController.js`
- [ ] Tabelas PostgreSQL: `encomendas`
- [ ] Implementar RN04: verificação de taxas em dia

#### RF05: Reserva de Áreas Comuns (PRIORIDADE ALTA)
- [ ] Criar modelo `src/models/reservaModel.js`
- [ ] Criar rota `src/routes/reservaRoutes.js`
- [ ] Criar controller `src/controllers/reservaController.js`
- [ ] Implementar RN03: limite de 2 vagas de garagem por unidade
- [ ] Implementar RN04: taxas em dia obrigatórias
- [ ] Tabelas PostgreSQL: `reservas`

#### RF06: Cadastro de Usuários e Permissões (PRIORIDADE MÉDIA)
- [ ] Criar modelo `src/models/userModel.js`
- [ ] Criar rota `src/routes/userRoutes.js`
- [ ] Criar controller `src/controllers/userController.js`
- [ ] Implementar autenticação JWT (middleware auth.js)
- [ ] Tabela PostgreSQL: `usuarios`
- [ ] Login/logout com geração de token

#### RF07: Consulta Status de Encomendas (PRIORIDADE MÉDIA)
- [ ] Implementar GET /api/encomendas/:id
- [ ] Filtrar por morador_id
- [ ] Status: recebida, entregue, retornada

#### RF08: Registro de Ocorrências (PRIORIDADE ALTA)
- [ ] Criar modelo `src/models/ocorrenciaModel.js`
- [ ] Criar rota `src/routes/ocorrenciaRoutes.js`
- [ ] Criar controller `src/controllers/ocorrenciaController.js`
- [ ] Tabela PostgreSQL: `ocorrencias`
- [ ] Implementar tipo, status, data_resolucao

#### RF09: Verificação de Autorizações de Visitante (PRIORIDADE MÉDIA)
- [ ] Implementar verificação de status 'autorizada' vs 'pendente'
- [ ] Listar visitas autorizadas por unidade
- [ ] Implementar lógica de recolhimento de visitante sem autorização (RN02)

#### RF10: Geração de Relatórios de Atividades (PRIORIDADE BAIXA)
- [ ] Criar relatório de atividades do condomínio
- [ ] Relatório por morador (visitas, encomendas, ocorrências)
- [ ] Período inicial/final
- [ ] Formato JSON para download/visualização

---

### Fase 3: Requisitos Não Funcionais (RNF01-RNF06)

#### RNF01: Tempo de Resposta < 200ms
- [ ] Implementar queries otimizadas no PostgreSQL
- [ ] Criar índices nas tabelas principais
- [ ] Testar performance com carga de dados

#### RNF02: Disponibilidade 99,5% ao Mês
- [ ] Configurar estratégias de backup PostgreSQL
- [ ] Testar recuperação de desastres
- [ ] Documentar procedimentos de manutenção

#### RNF03: Suportar 1.000 Usuários Simultâneos
- [ ] Testes de carga com ferramenta (k6, artillery, ou similar)
- [ ] Otimizar conexões de banco
- [ ] Configurar Redis para cache de sessões

#### RNF04: Criptografia TLS 1.2+
- [ ] Configurar HTTPS no Express com helmet
- [ ] Gerenciar certificados ou usar self-signed para desenvolvimento
- [ ] Testar conexões seguras

#### RNF05: Interface Compatível com Últimas 2 Versões dos Navegadores
- [ ] Testar interface no Chrome, Firefox, Safari, Edge
- [ ] Ajustar CSS/JS para compatibilidade
- [ ] Verificar responsividade em dispositivos móveis

#### RNF06: Tempo Máximo de Login 3 Segundos
- [ ] Otimizar fluxo de autenticação JWT
- [ ] Benchmark de performance de login
- [ ] Medir tempo desde submissão de credenciais até resposta

---

### Fase 4: Regras de Negócio (RN01-RN05)

#### RN01: Criança de até 5 anos não paga taxa, ocupa assento de colo (limitado a 1 por reserva)
- [ ] Validar na criação de reserva
- [ ] Contador de assentos de colo por reserva
- [ ] Lógica de isenção de taxa

#### RN02: Visitante sem autorização prévia deve ser recolhido e porteiro notificado imediatamente
- [ ] Implementar status 'não autorizado' vs 'autorizada'
- [ ] Lógica de notificação ao porteiro
- [ ] Endpoint para porteiro verificar visitantes pendentes

#### RN03: Cada unidade residencial tem limite de 2 vagas de garagem para reserva de áreas de estacionamento
- [ ] Constraint no PostgreSQL ou trigger
- [ ] Contador de vagas por unidade_id na tabela reservas
- [ ] Validar antes de confirmar reserva

#### RN04: Somente moradores com taxas em dia podem reservar áreas comuns do condomínio
- [ ] Verificar status taxa_em_dia na tabela moradores
- [ ] Query JOIN com unidades e moradores
- [ ] Bloquear reserva se taxas em atraso

#### RN05: É obrigatório o registro de todos os visitantes, mesmo que não haja permanência no condomínio
- [ ] Validar cadastro obrigatório ao POST /api/visitas
- [ ] Campo status sempre definido (não NULL)
- [ ] Histórico completo de visitantes

---

### Fase 5: Segurança e Deploy

#### Segurança
- [ ] Implementar middleware de segurança (helmet, CORS configurado)
- [ ] Validação de entrada de dados em todos os endpoints
- [ ] Proteção contra SQL injection (usar parámetros no pg)
- [ ] Hash de senha com bcryptjs (10 rounds)
- [ ] Middleware de autenticação JWT em rotas protegidas

#### Deploy (AWS - conforme ADR-003)
- [ ] Configurar conta AWS / credenciais
- [ ] Criar EC2 instance para aplicação Node.js
- [ ] Criar RDS PostgreSQL instance
- [ ] Configurar Redis (Elasticache ou self-hosted)
- [ ] Configurar TLS/SSL certificate
- [ ] Setup de variáveis de ambiente (.env)
- [ ] Scripts de deploy e rollback

#### Monitoramento
- [ ] Configurar logs estruturados (morgan já está configurado)
- [ ] Métricas de performance (tempo de resposta, uso de memória)
- [ ] Alertas de erro e disponibilidade
- [ ] Backup automático do banco de dados

---

### Marco de Entregas (Milestones)

| Marco | Data Estimada | Critérios de Aceite |
|-------|--------------|---------------------|
| **M1 - Arquitetura Validada** | Semana 2 | Diagramas C4, ADRs aprovados, .gitignore configurado |
| **M2 - API Funcional (RF01-RF04)** | Semana 5 | Endpoints CRUD testados, PostgreSQL com dados, autenticação JWT |
| **M3 - Módulos Completos (RF01-RF10)** | Semana 13 | Todas as rotas funcionando, regras de negócio implementadas |
| **M4 - Testes e Performance** | Semana 18 | RNF01 (200ms em 95% req), RNF03 (1000 usuários simulados), RNF02 (99,5% disponibilidade) |
| **M5 - Homologação e Produção** | Semana 20 | Deploy em AWS, domínio configurado, documentação completa |

---

### Controle de Branches

```
main           ← produção / versões release
feature/setup  ← setup inicial (commit 3c2b99e)
feature/estrutura ← desenvolvimento atual (commits recentes)
```

#### Fluxo de Trabalho Recomendado

1. **Novas features** são desenvolvidas em branches temporárias:
   ```bash
   git checkout feature/estrutura
   git pull
   git checkout -b feature/rf01-unidade
   # ... implementar RF01 ...
   git add .
   git commit -m "feat: RF01 - cadastro de unidade"
   git push origin feature/rf01-unidade
   git checkout feature/estrutura
   git merge --no-ff feature/rf01-unidade
   git branch -d feature/rf01-unidade
   ```

2. **Commits devem seguir convenção**:
   - `feat: nova funcionalidade`
   - `fix: correção de bug`
   - `docs: atualização de documentação`
   - `style: formatação de código`
   - `refactor: reestruturação sem mudança de behavior`
   - `test: adição de testes`

---

### Checklist Rápido Antes de Continuar

- [x] Estrutura de pastas criada
- [x] Dependências instaladas
- [x] .gitignore configurado
- [x] Diagramas e ADRs documentados
- [ ] RF01 implementado (próximo passo recomendado)
- [ ] Banco de dados PostgreSQL configurado
- [ ] Autenticação JWT funcional
- [ ] Testes manuais dos endpoints

---

**Próximo Passo Recomendado:** Implementar a **RF01 - Cadastro de Unidade** (`git checkout -b feature/rf01-unidade` a partir de `feature/estrutura`). Este é o requisito de maior prioridade e forma a base para as demais funcionalidades (muitos outros RFs dependem de unidade cadastrada).