# FreelaHub

Plataforma de gestão de projetos freelancers: cadastro, autenticação e ciclo de vida completo de
uma "ordem de serviço" — do orçamento ao carimbo de concluído.

**Monorepo com backend (API) e frontend (interface) desacoplados**, comunicando-se via REST.

---

## Stack

| Camada | Tecnologias |
|---|---|
| Backend | Python · FastAPI · PostgreSQL · SQLAlchemy · JWT · Swagger |
| Frontend | React · React Router · Vite · CSS com design tokens (sem framework de UI) |
| Infra | Docker Compose · GitHub Actions (CI: lint + testes) |

## Destaques técnicos

- **Arquitetura em camadas** no backend: rotas HTTP finas, regra de negócio isolada em `services/`, exceções de domínio traduzidas para HTTP em um único lugar
- **Autenticação JWT** com senhas com hash bcrypt, e regra de posse (só o dono edita/exclui seu projeto)
- **Paginação de verdade** na listagem de projetos (`skip`/`limit`/`total`)
- **14 testes automatizados** (backend) rodando em CI a cada push, com banco isolado em SQLite em memória
- **Design system funcional**: tokens de cor/tipografia/espaçamento documentados e demonstrados ao vivo em `/design-system` no frontend
- **Docker Compose** sobe API + banco com um comando

## Rodando o projeto completo

```bash
git clone <este-repositório>
cd freelahub

# 1. Backend + banco
docker compose up -d
# API disponível em http://localhost:8000/docs

# 2. Frontend
cd frontend
npm install
cp .env.example .env
npm run dev
# Interface em http://localhost:5173
```

Instruções detalhadas, incluindo como rodar sem Docker: [`backend/README.md`](backend/README.md) e
[`frontend/README.md`](frontend/README.md).

## Estrutura

```
freelahub/
├── backend/     → API FastAPI (rotas, services, models, testes)
├── frontend/    → Interface React (páginas, componentes, design system)
├── docker-compose.yml
└── .github/workflows/ci.yml   → lint + testes automáticos
```

## Screenshots

> Sugestão: depois de rodar o projeto localmente, tire prints da landing page, do dashboard e da
> página `/design-system` e coloque aqui — é a primeira coisa que um recrutador vê no README.

## Por que este projeto

Construído para demonstrar, de ponta a ponta: modelagem de dados, autenticação segura, separação
de responsabilidades no backend, consumo de API real no frontend, e a construção deliberada de um
sistema de design coerente — não apenas telas soltas.
