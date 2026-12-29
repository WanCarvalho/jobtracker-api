# JobTracker

Projeto organizado em duas aplicações independentes:

- `backend/`: API Java 21 + Spring Boot, testes, Docker e coleção Postman.
- `frontend/`: aplicação Angular com autenticação JWT e consumo da API.

## Backend

Com Java 21 instalado (o Maven 3.9.9 é baixado pelo Maven Wrapper):

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

No Linux ou macOS, use `./mvnw` no lugar de `.\mvnw.cmd`.

API em `http://localhost:8080`. Instruções e contratos completos em [backend/README.md](backend/README.md).

Para uma instalação nova com frontend, API, PostgreSQL e Mailpit, execute **na raiz**:

```powershell
docker compose up -d --build
```

Abra `http://127.0.0.1:4200`. O Caddy serve o build de produção do Angular e encaminha `/api` ao backend pela rede interna. Para adicionar ou atualizar somente o frontend quando a API já estiver saudável, use `docker compose up -d --build --no-deps frontend` na raiz. O PostgreSQL monta o volume Docker `jobtracker-api_jobtracker_data` em `/var/lib/postgresql/data`.

O projeto usa Docker Compose 2.20+ com suporte a `include`. Para alterar a porta local, defina `FRONTEND_PORT` no `.env` da raiz. Configure também `FRONTEND_URL` com a URL acessível pelo navegador para os links enviados por e-mail. Para publicação, coloque um proxy HTTPS à frente do frontend, configure essa URL com o domínio público e substitua as credenciais de desenvolvimento e o Mailpit.

## Frontend

Em outro terminal, com Node.js 24.6+ e npm:

```powershell
cd frontend
npm ci
npm start
```

Abra `http://localhost:4200`. Cadastre uma conta ou faça login. A interface permite consultar o dashboard, cadastrar empresas e criar e editar candidaturas. As etapas são compartilhadas e administradas pelo superadmin em `/admin/etapas`.

O proxy em `frontend/proxy.conf.json` encaminha `/api/**` para `http://127.0.0.1:8080`, sem mudanças de CORS ou segurança na API. Altere o destino se executar o backend em outra porta.

```powershell
cd frontend
npm run build
```

O build estático fica em `frontend/dist/jobtracker-frontend/browser`. No container, o roteamento da SPA e o proxy da API estão definidos em `frontend/Caddyfile`.

## Verificação do backend

```powershell
cd backend
.\mvnw.cmd test
```

Para rodar também os testes PostgreSQL (`*IT.java`), que exigem o Docker em execução:

```powershell
.\mvnw.cmd verify
```

Detalhes em [backend/README.md](backend/README.md#verificações-e-testes).

## Indicadores e filtros

O dashboard mostra total, em andamento, finalizadas e a distribuição por etapa. Candidaturas em etapas desativadas continuam no total e aparecem no grupo "Etapa desativada", e a soma da distribuição é igual ao total. "Finalizadas" significa etapa final do catálogo, não contratação. As regras completas estão em [backend/README.md](backend/README.md#indicadores-do-dashboard).

## Formatação

O frontend usa Prettier com dois espaços de indentação. Na pasta `frontend`,
execute `npm run format` para formatar ou `npm run format:check` para conferir.

O backend usa Spotless com Google Java Format no estilo AOSP, com quatro espaços
de indentação. Na pasta `backend`, execute `.\mvnw.cmd spotless:apply` para formatar ou
`.\mvnw.cmd spotless:check` para conferir. A primeira execução baixa o formatador pelo Maven.

As configurações ficam em `.editorconfig`, `frontend/.prettierrc` e `backend/pom.xml`.
Os arquivos de texto usam fim de linha LF no repositório, definido em `.gitattributes`.

## Integração contínua

O workflow `.github/workflows/ci.yml` roda em pull requests e na branch `main`, com dois jobs:

- `frontend`: Prettier (`npm run format:check`) e build Angular.
- `backend`: Spotless (`spotless:check`) e testes Java (`verify`, com H2 e PostgreSQL).

Os relatórios de teste ficam nos artefatos da execução. Versões fixadas: Node 24.6.0 com npm 11.5.1,
Temurin 21.0.13, Maven 3.9.9 pelo Maven Wrapper e PostgreSQL 16.4 nos testes.

Para que a falha bloqueie a aprovação, o administrador do repositório precisa criar uma regra de proteção
para `main` em **Settings > Branches**, com "Require status checks to pass before merging" e os checks
`frontend` e `backend` marcados. Essa configuração fica no GitHub e não é versionada no repositório.
