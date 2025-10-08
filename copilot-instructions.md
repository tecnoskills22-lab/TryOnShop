## Objetivo

Orientar agentes IA para trabalharem rapidamente neste repositório React + Vite (minimal). Conteúdo prático, baseado nos arquivos existentes em `src/` e na configuração em `package.json`.

## Visão geral do projeto

- Template React com Vite (HMR via `@vitejs/plugin-react`). Veja `vite.config.js`.
- Entrypoint: `index.html` -> `src/main.jsx` monta o app com `ReactDOM.createRoot`.
- Componente de rotas: `src/App.jsx` usa `react-router-dom` (Routes/Route). Rotas atuais:
  - `/` -> `Home`
  - `/profile` -> `Profile`

Arquivos chave: `src/main.jsx`, `src/App.jsx`, `src/assets/Home.jsx`, `src/assets/Profile.jsx`.

## Scripts e fluxo de desenvolvimento

- Iniciar dev server (HMR): `npm run dev`
- Build de produção: `npm run build`
- Preview do build: `npm run preview`
- Lint: `npm run lint` (executa `eslint .`).

Exemplo (PowerShell):

```powershell
npm install
npm run dev
```

Observação importante: `package.json` contém uma `overrides` que mapeia `vite` para `npm:rolldown-vite@7.1.14`. Evite atualizar `vite` sem verificar compatibilidade do plugin React.

## Convenções e padrões específicos descobertos

- Componentes "simples" estão em `src/assets/` (ex.: `Home.jsx`, `Profile.jsx`). No entanto, `src/App.jsx` atualmente importa `./Home` e `./Profile` (sem `assets/`) — isso é inconsistente. Ao modificar imports, prefira caminhos explícitos (`./assets/Home`) ou mover os componentes para `src/`.
- Router: usa a API moderna (`<Routes>` + `<Route path=... element={<X/>} />`) compatível com react-router v6+ (o `react-router-dom` aqui é `^7.9.3`).
- Render: `src/main.jsx` usa `React.StrictMode` e `ReactDOM.createRoot`, padrão React 18+.

## Padrões de edição que o agente deve seguir

- Preserve o estilo atual: JSX simples, sem TypeScript. Não introduza TS automaticamente.
- Quando ajustar import paths, verifique `npm run lint` e tente iniciar `npm run dev` localmente (ou peça ao mantenedor para testar) para validar.
- Evitar alteração de dependências principais sem justificar (ex.: alteração do mapeamento `vite`/`rolldown-vite`).

## Erros e armadilhas detectadas (guia rápido para correções)

- Import paths inconsistentes: se um PR muda `src/App.jsx` imports, atualize ou mova arquivos em `src/assets/` para corresponder. Exemplo de correção preferida em `src/App.jsx`:
  - `import Home from "./assets/Home";`
  - `import Profile from "./assets/Profile";`
- Dependências: projeto espera React 19 e react-router-dom v7 — use a API mostrada em `src/App.jsx`.

## Integrações e dependências externas

- React, ReactDOM, react-router-dom (definidos em `package.json`).
- ESLint configurado via dependências dev; regra de lint é executada por `npm run lint`.

## Como revisar PRs/commits rapidamente (checklist)

1. Rodar `npm run lint` e verificar imports quebrados.
2. Executar `npm run dev` e testar rota `/` e `/profile` manualmente.
3. Verificar que `package.json` não alterou o `overrides` de `vite` sem razão.

## Perguntas para o mantenedor (quando em dúvida)

- Deseja que componentes fiquem em `src/assets/` ou que sejam movidos para `src/components/` ou `src/`? Isso define se devemos ajustar imports ou mover arquivos.
- Qual versão mínima de Node deve ser suportada? (recomendo Node 18+ para React 19).

---

Se quiser, adapto este ficheiro para incluir exemplos de PRs aceitos, padrões de mensagens de commit, ou instruções para testes automatizados (atualmente não há testes no repositório).
