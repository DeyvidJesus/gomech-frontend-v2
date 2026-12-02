# GoMech Frontend: contexto para o Claude Code

SPA do GoMech: React 19, TypeScript, Vite, TanStack Router (rotas por arquivo) e TanStack Query, Zustand e Tailwind. Faz parte do workspace `gomech` (repositório raiz). Produto, roadmap e decisões ficam lá, em `docs/produto/`. Leia o `CLAUDE.md` da raiz antes de planejar uma funcionalidade.

## Comandos

```bash
npm ci
npm run dev       # http://localhost:5173; API em VITE_API_URL (padrão da stack: http://localhost:8080/api/v1)
npm run lint      # ESLint
npm run build     # tsc -b + vite build; é o que a CI roda junto com o lint
```

Não há runner de testes configurado. Se uma tarefa pedir testes de componente, proponha o Vitest antes de adicionar.

## Estrutura

```text
src/
├── app/          # queryClient e router
├── routes/       # rotas por arquivo (TanStack Router); ex.: operations.inspections.$id.tsx
├── features/     # um diretório por módulo de negócio: ai, analytics, billing, crm, finance, iam, inventory, operations, tools
├── shared/       # componentes, serviços e hooks transversais (ex.: shared/components/auth)
└── routeTree.gen.ts   # GERADO pelo plugin do TanStack Router; não edite à mão
docs/ui/          # DESIGN_SYSTEM.md, COMPONENT_LIBRARY.md, UI_CONVENTIONS.md
```

Rotas públicas, sem login, para o cliente final da oficina: `portal.quotes.$id` (aprovação de orçamento) e `portal.vehicles.$id.history` (histórico do veículo).

## Regras

- **Fronteira entre features:** não importe arquivos internos de outra feature (`@/features/*/internal/*`). Use o que a feature exporta publicamente. O ESLint bloqueia.
- **Dados do servidor** via TanStack Query; **estado de cliente** via Zustand. Não duplique dados do servidor em store.
- **UI:** siga `docs/ui/` deste repositório e os tokens em `docs/design/` da raiz.
- **Gating de funcionalidade:** use `useEntitlement` / `RequireEntitlement` (`shared/components/auth`). Capacidades de IA que ainda são mock ficam escondidas atrás de flag (DP-003, DP-005).
- **Portais públicos** são vistos pelo cliente da oficina no celular: mobile primeiro, texto simples, sem jargão.

## Estado (dez/2026)

- `lint` sem erros, com 75 avisos; `build` passa.
- Bundle principal de ~1,38 MB (aviso do Vite): code splitting está no backlog.

## Git

Branch por tarefa (`feature/`, `fix/`, `chore/`, `docs/`), PR para `master`, Conventional Commits com escopo da feature (`feat(operations): ...`). Depois do merge, atualize o ponteiro do submódulo na raiz.
