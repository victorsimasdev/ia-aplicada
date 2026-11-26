# IA Aplicada — Planejamento de produto com GStack

Atividade da disciplina de IA Aplicada: instalar o [GStack](https://github.com/garrytan/gstack) em um agente local e planejar um produto começando pela skill `/office-hours`.

## Produto planejado: Caixinha

App web simples para dividir gastos entre colegas de república. Registra quem pagou o quê e, com um clique, mostra o menor número de transferências (Pix) para zerar as contas de todos. Sem cadastro e sem instalar nada.

## Etapas realizadas

1. **Agente local:** Claude Code (v2.1.332) no Windows 10.
2. **GStack:** clonado em `~/.claude/skills/gstack` e instalado com `./setup` (requer Git, Bun e Node.js).
3. **Planejamento:** sessão `/office-hours` em modo *Builder* (aprendizado), passando por perguntas, desafio de premissas e escolha entre alternativas.

## Entregáveis

| | Arquivo | Conteúdo |
|---|---|---|
| a | [print-office-hours.png](print-office-hours.png) | Captura de tela do GStack rodando o `/office-hours` no Claude Code |
| b | [office-hours-grilling.md](office-hours-grilling.md) | Sessão de perguntas e respostas (grilling) |
| c | [planejamento-caixinha.md](planejamento-caixinha.md) | Planejamento do produto: escopo, dados, algoritmo, telas e plano de entrega |

## Como reproduzir

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
cd ~/.claude/skills/gstack && ./setup
```

Depois, dentro do Claude Code:

```
/office-hours Caixinha: app web simples para dividir gastos entre colegas de república
```
