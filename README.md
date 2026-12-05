# UFMS Controle 2027

Aplicação web local (sem backend) para controle pessoal da preparação para o concurso **UFMS/FAPEC 2027** (Cargo: Técnico em Educação / Processos Educacionais / Assuntos Estudantis — códigos 324 a 330).

## O que já vem pronto

- Projeto pré-configurado (nome, banca, cargo, datas, carga horária).
- 5 disciplinas do edital + bloco de Planejamento/Revisão/Simulado.
- Conteúdos programáticos cadastrados.
- Cronograma completo de **06/12/2026 a 16/01/2027** (42 dias, 3h/dia, **126h**).
- Tarefas pré-carregadas.
- Referências oficiais iniciais (links do edital).
- Mapas mentais iniciais (um por disciplina, nó central pronto).

## Funcionalidades

- Dashboard "Meu dia" com sessões do dia, progresso e próximos passos.
- Cronograma diário/semanal/mensal com remarcação (mantém data original).
- Disciplinas/edital com status por assunto (lista/tabela/kanban), domínio, dificuldade e anotações pessoais.
- Tarefas (hoje/futuras/atrasadas/concluídas/revisão), com prioridade/prazo/disciplina/assunto.
- Mapas mentais visuais (React Flow): criar/editar/conectar/mover/colorir nós, salvar, exportar PNG/SVG/JSON.
- Revisões (1/7/15/30 dias configuráveis) e lista de pendentes/atrasadas.
- Cronômetro e registro manual de tempo (planejado x realizado).
- Estatísticas reais (sem dados fictícios) + registro manual de resultados de simulados.
- Referências e anotações pessoais.
- Backup JSON (exportar/importar) + reinicialização segura.
- Tema claro/escuro.
- Persistência local em **IndexedDB** (não apaga ao atualizar).

## Importante

- Os dados ficam **somente neste navegador** (sem sincronização automática entre dispositivos).
- O app **não** fornece aulas, questões, correção automática, IA ou busca automática na internet.
- Use "Exportar backup JSON" regularmente.

## Tecnologias

- React + TypeScript + Vite
- Tailwind CSS
- IndexedDB (`idb`)
- React Router (`HashRouter`, compatível com GitHub Pages)
- React Flow (`@xyflow/react`) para mapas mentais
- Recharts para gráficos

## Rodar localmente

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Publicação no GitHub Pages

1. Crie um repositório no GitHub (ex.: `controleUFMS`).
2. Envie o projeto para a branch `main`.
3. Em **Settings → Pages → Build and deployment**, selecione **Source: GitHub Actions**.
4. O workflow `.github/workflows/deploy.yml` faz build e deploy automático.
5. O `vite.config.ts` está configurado com `base: '/controleUFMS/'`. Se o nome do repositório mudar, ajuste esse valor.

## Estrutura principal

- `src/data/seed.ts` — dados pré-carregados (edital + cronograma).
- `src/db/db.ts` — IndexedDB, migração, backup/import.
- `src/app/store.tsx` — estado global + persistência.
- `src/pages/*` — telas da aplicação.
