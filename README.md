# IAplaner_V2 — Industrial Planner

**Online:** https://golliasblack.github.io/IAplaner_V2/

## A ideia

O Industrial Planner é um sistema de **planejamento de manutenção industrial por motor de aprendizado**.
Ele existe para três coisas:

1. **Reduzir conflitos** — apontar antes da execução onde duas atividades se atrapalham (mesmo recurso, mesma área, mesmo equipamento, mesma infraestrutura crítica, recurso especial ou requisito de segurança).
2. **Otimizar os recursos** — distribuir as horas entre equipes e pessoas respeitando capacidade, calendário, prioridade e custo, evitando sobrecarga e ociosidade.
3. **Buscar a melhor forma de planejar** — aprender com o que já foi planejado e executado (duração, equipe, sequência de etapas) e sugerir o método, em vez de começar do zero a cada ordem.

A IA **sugere e explica; quem decide é o planejador**. Nenhuma sugestão altera o cronograma sozinha.

## Como o motor de aprendizado funciona

- Aprende com as OMs (importadas do SAP, por exemplo IW38/IW49N, ou cadastradas): descrição, equipamento, duração (HH), equipe usada, sequência de etapas.
- Quando aparece uma OM parecida, sugere duração, equipe e etapas, com a confiança e a base (quantas ocorrências históricas sustentam a sugestão).
- O aprendizado é **isolado por organização/unidade**: cada empresa ou unidade vê e usa só o próprio histórico. Uma unidade troca o rolamento em 30 min e outra em 2 h — o método pode ser o mesmo, a duração não.
- O treinamento é atualizado conforme o uso e pode ser **exportado** (backup) e importado de novo.
- Provedor de IA externo é **opcional** (Anthropic, OpenAI, Ollama ou endpoint personalizado) e serve de apoio ao aprendizado interno. A chave de uma IA compartilhada da organização fica só no servidor (Edge Function), nunca no navegador.

## O que o sistema faz

| Área | Recursos |
|---|---|
| Planejamento | Quadro, Gantt (zoom hora/dia/semana/mês), Kanban, Lista, Portfólio de paradas, Frentes de trabalho |
| Motor de prazos | CPM com dependências FS/SS/FF/SF e defasagem, detecção de ciclos, caminho crítico, folgas |
| Recursos | Equipes, recursos especiais, calendários e turnos, nivelamento, programação em lote e automática |
| Conflitos | Interferência por recurso, área, equipamento e recurso especial; mapa de infraestrutura compartilhada (só admin) |
| Segurança operacional | Requisitos LOTO / PT / APR, trabalho em altura, espaço confinado; bloqueia a execução sem liberação |
| Cenários | What-if ("e se eu perder um recurso?"), comparação de cenários, baseline |
| Gestão | EVA/EVM e Curva S, Control Room (modo TV), Andon, apontamento, eventos, relatórios com avisos da IA |
| Dados | Importação SAP (xlsx/csv/html) sem destruir o planejamento existente, histórico com desfazer/refazer, verificação de integridade, backup |

## Arquitetura

- **Arquivo único** (`index.html`), sem build: HTML + CSS + JavaScript em módulos `window.IPP.*`.
- **Local primeiro:** IndexedDB no navegador — funciona offline.
- **Nuvem (opcional):** Supabase (Postgres, Auth, Realtime, Edge Functions).
  - Cada organização enxerga só os próprios dados (RLS nas tabelas operacionais, filtrando por organização).
  - Perfis: Usuário, Planejador, Gerente e Administrador; novos cadastros são aprovados por um administrador.
  - Controle de versão por registro (bloqueio otimista), exclusão lógica e sincronização automática.
- `vendor/supabase.js` é a biblioteca do Supabase servida junto com o site (sem depender de CDN).
- `.github/workflows/supabase-keepalive.yml` mantém o projeto Supabase do plano gratuito ativo.

## Segurança

- Nenhuma chave ou segredo vai neste repositório (ele é público). A chave pública (`anon`) do Supabase é feita para ficar no navegador; o acesso real é decidido pelas políticas RLS do banco.
- No modo local, o controle de perfil é apenas de interface (não é barreira de segurança). Para uso corporativo, use o modo nuvem.
- O login silencioso por portal (`?ipp_user=` / `postMessage`) só aceita mensagens da janela-pai e nunca entra como administrador ou gerente.

## Publicação

O site é estático: qualquer commit na branch `main` atualiza o GitHub Pages (e o deploy do Vercel ligado ao repositório). Não há etapa de build.

## Estado e próximos passos

Já funcional como planejador assistido. Evolução prevista: calendário único para todos os motores (incluindo a programação automática), nivelamento respeitando dependências, interferência entre áreas e segurança como restrições de primeira classe, otimizador multiobjetivo (prazo, custo, risco) e divisão do arquivo em módulos.

---
Desenvolvido por Black and White — *Technology Ahead of Time*.
