# linkedin-agent-skill

Fork pessoal do pacote de 11 skills `li-*` (MIT). Uso duplo: desenvolver as
skills e rodar o LinkedIn do Gustavo com elas.

## Onde está cada coisa

- `skills/li-*` é a fonte. `.claude/skills/li-*` são symlinks para ela, então
  editar a skill já vale nesta sessão.
- Dados pessoais ficam em `./linkedin/` (ignorado no git, nunca commitar; não
  rodar `git clean -x`). `~/.claude/linkedin` é symlink para cá, que é o
  caminho que as skills leem: `voice.md`, `plano-perfil.md`, `plan.md`,
  `log.md`, `drafts/`. Versões antigas: `*.2026-09.md`.
- `graphify-out/` é o grafo do código (ignorado no git). Atualize com
  `graphify update .` depois de mudar scripts.

## Ferramentas

- **Linear**: workspace `ramos-software-factory`, time `RDT`. O plugin do
  Linear (`mcp__plugin_engineering_linear__*`) está conectado a esse workspace
  desde 29/11; o Orca (`orca linear ...`) também funciona. Issues de LinkedIn
  levam as labels `LinkedIn` (grupo "Projeto", o mesmo dos outros projetos)
  e `conteudo`, **sem prefixo no título**.
- **Orca**: repo `linkedin-agent-skill` registrado. As automações de rascunho
  rodam por `orca automations` (veja `orca automations list`).
- **graphify**: perguntas sobre a estrutura do código vão primeiro para
  `graphify query "..."`.
- **ponytail**: instalado como plugin. O Gustavo prefere sem ele aqui; liga com
  `/ponytail:ponytail` se precisar.

## Regras que não mudam

1. Nada é postado sem o "sim" explícito do Gustavo. Automação só gera
   rascunho e abre issue no Linear.
2. Número inventado jamais. Sem dado real, `{{seu número}}` e sinalizar.
3. Todo rascunho passa por `skills/li-human/humanize.py` e `detect.py` antes
   de chegar ao Gustavo.
4. Voz B do `voice.md`. Posts bilíngues (EN em cima, PT embaixo).
5. Posicionamento: dev backend .NET / full-stack. Python e automação não são
   oferta.
