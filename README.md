# Prisma — Painel da Ouvidoria

Painel administrativo da Ouvidoria de Recife para **triagem inteligente de denúncias urbanas**.

## Posição na arquitetura

O M8 é a única peça do sistema que roda no **navegador do cidadão/gestor**, não em um serviço de backend — e por isso é o único módulo que **não fala RabbitMQ**. Toda a comunicação é feita via REST, direto do navegador para a porta HTTP de cada módulo (M1, M2, M3, M4, M5, M6, M7 e M9), sem passar por um servidor intermediário do M8.

## Como rodar

```bash
npm install
npm run dev      # ambiente de desenvolvimento (http://localhost:5173)
```

Outros scripts:

```bash
npm run build    # build de produção em dist/
npm run preview  # serve o build de produção
npm run lint     # ESLint
```

> Requer Node.js 18+.

### Via Docker (junto com o sistema completo)

```bash
# na raiz do projeto prisma-infra
docker compose up --build
```

O painel fica disponível em `http://localhost:8080`, servido por nginx a partir do build estático (`npm run build`).

## Telas

O sistema tem duas faces que compartilham a mesma identidade visual: o **portal
público** do cidadão (sem login) e o **painel da gestão** (área restrita).

### Portal público (cidadão)

| Rota           | Tela                | O que mostra |
|----------------|---------------------|--------------|
| `/portal`      | Home                | Página inicial: hero, "como funciona" (registro → IA → órgão), números e chamadas para ação |
| `/denunciar`   | Fazer denúncia      | Formulário em 4 passos (dados → anexo/localização → revisão → protocolo) com validação e contador de caracteres. Envia a denúncia de verdade para o M1 |
| `/acompanhar`  | Acompanhar denúncia | Consulta por número de protocolo, agregando dados reais do M1 (dados), M2 (classificação), M3 (priorização) e M5 (encaminhamento) |

> O portal é navegável sem autenticação. O botão **"Área restrita"** leva ao
> login da gestão; o login tem o atalho **"Voltar ao portal público"**.

### Painel da gestão (área restrita)

| Rota             | Tela              | O que mostra |
|------------------|-------------------|--------------|
| `/`              | Dashboard         | KPIs do dia, feed "chegando hoje", pendências de revisão e alertas de recorrência — consulta M1, M2 e M7 |
| `/mapa`          | Mapa              | Mapa de calor de criticidade por bairro, a partir dos dados de recorrência do M7 |
| `/denuncias`     | Denúncias         | Lista com filtros (todas / pendentes / encaminhadas), busca e divergência cidadão↔IA — agrega M1, M2, M3 e M5 |
| `/denuncias/:proto` | Detalhe        | Texto da manifestação, veredito da IA, linha do tempo da triagem e encaminhamento — agrega M1, M2, M3, M5, M6 e M9 |
| `/orgaos`        | Órgãos Públicos   | Ranking de encaminhamentos (M7) e **CRUD completo de secretarias contra o M9** (criar, editar, ativar/desativar) |
| `/notificacoes`  | Notificações      | Feed de notificações por tipo, consumindo a API do M6 (listar, marcar como lida) |

A separação entre portal público e painel restrito é feita **por rota**, não por build separado: `App.jsx` mantém uma lista de rotas "standalone" (`/login`, `/portal`, `/denunciar`, `/acompanhar`) que renderizam sem a sidebar; as demais passam por `requireAuth` em `AppRoutes.jsx`, que redireciona para `/login` se não houver sessão. A autenticação hoje é **mockada em memória** (`src/data/mockUser.js`) — não há backend de autenticação no projeto.

## Estrutura

```
src/
├── main.jsx                 # ponto de entrada
├── App.jsx                  # define layout (com/sem sidebar) por rota
├── index.css                # base global
├── styles/theme.css         # tokens de design (cores, criticidade, espaçamento)
├── routes/AppRoutes.jsx     # definição das rotas + proteção das rotas restritas
├── layouts/                 # AppLayout (sidebar + área de conteúdo)
├── components/              # Icon, Badges (criticidade/status/IA), PageHeader, PublicTopbar
├── services/                # um arquivo por módulo backend — fetch + tratamento de erro
│   ├── denunciasService.js  #   M1 (ingestão/CRUD de denúncias)
│   ├── m2Service.js         #   M2 (classificação)
│   ├── m3Service.js         #   M3 (priorização)
│   ├── m4Service.js         #   M4 (recorrência)
│   ├── m5Service.js         #   M5 (roteamento)
│   ├── m6Service.js         #   M6 (notificações)
│   ├── m7Service.js         #   M7 (analytics / mapa de calor)
│   └── secretariasService.js#   M9 (CRUD de secretarias)
├── data/                    # dados estáticos de apoio (não é mock de negócio)
│   ├── mockUser.js          #   credencial de demo do login
│   ├── mockProtocolo.js     #   opções de assunto do formulário de denúncia
│   └── mockNotificacoes.js  #   rótulos dos tipos de notificação
└── pages/                   # Portal/Home, Denunciar, Acompanhar (público) + Dashboard, Mapa, Denuncias, Orgaos, Notificacoes, Login
```

> `data/` também guarda `mockDashboard.js`, `mockDenuncias.js` e `mockOrgaos.js`, remanescentes da fase de protótipo anterior à integração com o backend — não são mais importados por nenhuma tela.

## Integração com o backend

Cada arquivo em `src/services/` encapsula as chamadas `fetch` para um módulo específico, lendo a URL base de uma variável de ambiente Vite:

| Serviço | Módulo consumido | Variável de ambiente | Padrão (dev local) |
|---------|-------------------|----------------------|---------------------|
| `denunciasService.js` | M1 — Ingestão | `VITE_M1_URL` | `http://localhost:8001` |
| `m2Service.js` | M2 — Classificação | `VITE_M2_URL` | `http://localhost:8002` |
| `m3Service.js` | M3 — Priorização | `VITE_M3_URL` | `http://localhost:8003` |
| `m4Service.js` | M4 — Recorrência | `VITE_M4_URL` | `http://localhost:8004` |
| `m5Service.js` | M5 — Roteamento | `VITE_M5_URL` | `http://localhost:8005` |
| `m6Service.js` | M6 — Notificações | `VITE_M6_URL` | `http://localhost:8006` |
| `m7Service.js` | M7 — Analytics | `VITE_API_ANALYTICS` | `http://localhost:8007` |
| `secretariasService.js` | M9 — Secretarias | `VITE_M9_URL` | `http://localhost:8009` |

**Importante sobre essas variáveis:** como o projeto usa Vite, toda variável `VITE_*` é resolvida em **tempo de build** — o valor é embutido diretamente no bundle JavaScript gerado, não é lido em tempo de execução do container. Por isso, no `Dockerfile`, elas chegam como `ARG`/`ENV` do estágio de build, e no `docker-compose.yml` da raiz são passadas como `build.args` do serviço `m8-frontend`, não como `environment` (isso não teria efeito).

Depois do build, o resultado (HTML/CSS/JS estático) é servido por nginx (`nginx.conf`), com fallback de SPA (`try_files $uri $uri/ /index.html`) para que rotas do React Router funcionem em acesso direto pela URL.

## Sistema de design

Identidade reaproveitada do protótipo Prisma Recife:

- **Marca:** azul Recife `#005AA7` (sidebar escura `#003B6F`)
- **Criticidade:** Crítico `#D62828` · Alto `#E1742A` · Médio `#E9A23B` · Baixo `#2A9D8F`
- **Divergência da IA / revisão:** roxo `#7A4FBF`
- **Encaminhado:** verde `#2A9D8F`

Os tokens ficam centralizados em `src/styles/theme.css`.

## Testes

Ainda não há testes automatizados neste módulo.

## Observações

- Praticamente todas as telas consomem dados reais via REST dos módulos correspondentes (ver tabela de integração acima). O que permanece estático hoje é apenas o que não tem contrapartida de backend: a autenticação (login mockado em memória) e pequenas listas de opção de formulário (assuntos, rótulos de tipo de notificação).
- O Redis definido no `docker-compose.yml` para este módulo (`db-m8`) está provisionado mas não é usado ativamente pela aplicação — reservado para sessão/cache caso a autenticação evolua para um backend real.
- As posições do mapa de calor são aproximadas para visualização e não coordenadas geográficas oficiais.
