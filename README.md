# EfficiencIA

[![Status](https://img.shields.io/badge/status-em_desenvolvimento-yellow)](https://github.com/ok-kioo/EfficiencIA)
[![Licença](https://img.shields.io/badge/licença-AGPL--3.0-blue)](LICENSE)
[![Versão](https://img.shields.io/badge/versão-0.1.0-informational)](https://github.com/ok-kioo/EfficiencIA)
[![Contribuições](https://img.shields.io/badge/contribuições-aberto-brightgreen)](CONTRIBUTING.md)

Plataforma para modelagem, validação e análise de processos BPMN com apoio de Inteligência Artificial.

## Sobre

O EfficiencIA permite criar projetos, modelar fluxos BPMN no navegador e solicitar análises automatizadas. A plataforma utiliza agentes de IA por meio do n8n para identificar gargalos, erros de modelagem, oportunidades de automação e melhorias operacionais.

Público-alvo:

- Analistas de processos e negócios;
- Gestores de operações;
- Profissionais de gerenciamento de processos;
- Equipes responsáveis pela melhoria contínua.

Diferenciais:

- Modelagem BPMN com `bpmn-js`;
- Análises estruturadas com agentes de IA;
- Orquestração de workflows com n8n;
- Armazenamento vetorial de conhecimento com Qdrant;
- Execução local de modelos de linguagem com Ollama;
- Arquitetura multitenant com PostgreSQL e Row Level Security (RLS);
- Geração de relatórios em PDF.

## Demonstração

O ambiente local fica disponível em:

- Front-end: `http://localhost:8080`
- API: `http://localhost:3000`
- n8n: `http://localhost:5678`

### Exemplo de projeto

<a href="https://ibb.co/6JWTh7kL"><img src="https://i.ibb.co/7N1ZcdqL/34b89eb1-3ed9-442a-bd94-25fc0b998ef9.png" alt="34b89eb1-3ed9-442a-bd94-25fc0b998ef9" border="0"></a><br /><a target='_blank' href='https://pt.imgbb.com/'>exemplos de html imgbb</a><br />

## Funcionalidades

- [x] Criação e gerenciamento de projetos;
- [x] Importação e edição de diagramas BPMN;
- [x] Visualização de processos no navegador;
- [x] Análise automática de processos por IA;
- [x] Identificação de gargalos e erros de modelagem;
- [x] Sugestões de melhoria e automação;
- [x] Avaliação estruturada da qualidade do processo;
- [x] Geração de relatórios em PDF;
- [x] Cadastro, autenticação JWT e login com Google;
- [x] Controle de acesso por plano;
- [x] Isolamento multitenant com RLS;
- [x] Integração com n8n, Ollama e Qdrant.

## Tecnologias

### Front-end

- React 19;
- TypeScript;
- TanStack Router e TanStack Query;
- Tailwind CSS 4;
- Radix UI;
- bpmn-js;
- jsPDF;
- Vite.

### Back-end

- Node.js;
- Express;
- TypeScript;
- Zod;
- JWT e bcryptjs;
- PostgreSQL client (`pg`).

### Banco de dados e armazenamento

- PostgreSQL 16;
- Supabase ou PostgreSQL compatível;
- Redis 7;
- Qdrant;
- Ollama.

### Ferramentas e infraestrutura

- n8n;
- Docker e Docker Compose;
- Bun;
- npm;
- Git.

## Pré-requisitos

Antes de iniciar, instale:

- [Git](https://git-scm.com/);
- [Node.js](https://nodejs.org/) 20 ou superior;
- [Bun](https://bun.sh/) para os scripts do monorepo;
- [Docker](https://www.docker.com/) e Docker Compose;
- Uma instância PostgreSQL ou Supabase;
- Uma instância n8n para processamento das análises.

Verifique as ferramentas disponíveis:

```bash
git --version
node --version
bun --version
docker --version
docker compose version
```

## Instalação

### Docker Compose

O Docker Compose inicia o front-end, back-end, Redis, n8n, Qdrant e Ollama.

#### 1. Clone o repositório

```bash
git clone https://github.com/ok-kioo/EfficiencIA.git
cd EfficiencIA
```

#### 2. Configure o ambiente

```bash
cp .env.docker.example .env
```

Configure a conexão PostgreSQL/Supabase, o segredo JWT e as demais variáveis necessárias no arquivo `.env`.

#### 3. Inicie os serviços

```bash
docker compose up -d
```

#### 4. Execute as migrations

As migrations são executadas automaticamente na inicialização do back-end.

#### 5. Acesse a aplicação

- Front-end: `http://localhost:8080`;
- API: `http://localhost:3000`;
- n8n: `http://localhost:5678`;
- Qdrant: `http://localhost:6333`.

Para acompanhar os logs:

```bash
docker compose logs -f backend
```

Para interromper os serviços:

```bash
docker compose down
```

## Configuração

Crie o arquivo `.env` a partir do modelo correspondente ao seu modo de execução.

Variáveis principais:

```env
DATABASE_URL=postgresql://usuario:senha@host:5432/postgres
FRONTEND_URL=http://localhost:8080
VITE_API_URL=http://localhost:3000
JWT_SECRET=troque-este-valor
JWT_EXPIRES_IN=7d
N8N_WEBHOOK_URL=http://n8n:5678/webhook/assist-bpmn
N8N_TIMEOUT_MS=60000
```

Não versione credenciais, tokens, senhas ou arquivos `.env` com dados sensíveis.

### Configuração do n8n

O arquivo `n8n/efficiencIA.json` contém o workflow de análise utilizado pela plataforma.

1. Acesse `http://localhost:5678`;
2. Crie a conta de administrador;
3. Importe o arquivo `n8n/efficiencIA.json`;
4. Configure as credenciais utilizadas pelo workflow;
5. Confirme o webhook `assist-bpmn`;
6. Baixe o modelo utilizado pelo Ollama:

```bash
docker exec -it ollama ollama pull <nome-do-modelo>
```

7. Salve e ative o workflow.

O Ollama está disponível na rede Docker em `http://ollama:11434`. O Qdrant está disponível em `http://qdrant:6333`.

## Testes

O repositório disponibiliza atualmente validações de compilação e lint no front-end:

```bash
cd frontend
bun run lint
bun run build
```

Para validar o back-end:

```bash
cd backend
npm run build
```

Não há ainda uma pasta de testes automatizados configurada no projeto.

## Docker

Construir o front-end:

```bash
docker build -t efficiencia-frontend ./frontend
```

Construir o back-end:

```bash
docker build -t efficiencia-backend ./backend
```

Executar toda a infraestrutura:

```bash
docker compose up -d
```

## Estrutura do Projeto

```text
EfficiencIA/
├── backend/
│   ├── migrations/
│   ├── src/
│   │   ├── infra/
│   │   └── modules/
│   ├── Dockerfile
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── contexts/
│   │   ├── lib/
│   │   ├── pages/
│   │   ├── routes/
│   │   └── services/
│   ├── Dockerfile
│   └── package.json
├── n8n/
│   └── efficiencIA.json
├── docker-compose.yml
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Contribuição

Contribuições são bem-vindas. Antes de enviar alterações, consulte o arquivo [CONTRIBUTING.md](CONTRIBUTING.md) para conhecer o fluxo de branches, regras de Pull Request e convenções adotadas.

Este projeto utiliza [Conventional Commits](https://www.conventionalcommits.org/) para padronização das mensagens de commit.

Ao contribuir, você declara que suas alterações podem ser distribuídas sob os termos da licença deste repositório.

## Licença

Este projeto está licenciado sob os termos da [GNU Affero General Public License v3.0 ou posterior](https://www.gnu.org/licenses/agpl-3.0.html).

Consulte o arquivo [LICENSE](LICENSE) para obter o texto completo da licença.

## Suporte

Para reportar um problema ou sugerir uma melhoria, abra uma [Issue](https://github.com/ok-kioo/EfficiencIA/issues) descrevendo:

- Passos para reproduzir o problema;
- Comportamento esperado;
- Comportamento atual;
- Logs ou mensagens de erro;
- Sistema operacional e versões utilizadas.

## Contribuidores

<a href="https://github.com/EvertnRS">
  <img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/840eeb2e-2866-4a83-a86b-e97a498bde9f" />
</a>

<a href="https://github.com/ok-kioo">
  <img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/f7da043e-005d-4c5c-a4ab-75fdec3ed861" />
</a>

</a>

---

<div align="center">

### EfficiencIA

**Transformando processos em decisões inteligentes.**



<p align="center">
  <a href="https://github.com/usuario/nome-do-projeto">
    <img src="https://img.shields.io/badge/⭐-Favorite_o_projeto-yellow" alt="Star no projeto">
  </a>
</p>
