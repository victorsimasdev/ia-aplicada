# Sessão /office-hours — Grilling (perguntas e respostas)

**Ferramenta:** GStack `/office-hours` rodando no Claude Code (Windows)
**Data:** 26/11/2026
**Ideia inicial:** "Caixinha" — app web para controlar gastos compartilhados entre colegas de república (quem pagou o quê, quem deve a quem).

---

## D1 — Qual o seu objetivo com o projeto?

Opções: Startup · Intraempreendedorismo · Pivot · Hackathon · Open source · **Aprendizado** · Diversão

**Resposta:** Aprendizado.
**Efeito:** a sessão entra em *Builder mode* (parceiro de brainstorm focado em construir algo usável, sem perguntas de mercado/investimento).

## Q1 — Qual a versão mais legal do Caixinha? O que faria um colega dizer "uau"?

Opções sugeridas: acerto em 1 clique · foto do cupom fiscal dividindo itens · placar da república

**Resposta:** **Acerto em 1 clique** — o app mostra o menor número de Pix necessários para zerar todo mundo ("João paga R$ 40 para Ana e pronto").

## Q2 — Qual o caminho mais rápido para algo que você já consiga usar e mostrar?

Opções: HTML+JS local (localStorage, sem login) · Web com backend (Node + banco, contas)

**Resposta:** **HTML+JS local.** Uma página, dados salvos no navegador, sem servidor.

## Q3 — O que existe de mais parecido e como o seu é diferente?

Referências: Splitwise, planilha compartilhada do grupo.

**Resposta:** **Zero cadastro** — abre e usa: sem conta, sem instalar app, sem anúncio.

## Desafio de premissas

1. A dor real é o **acerto de contas no fim do mês**, não o registro de gastos.
2. **Um aparelho só** (de quem organiza) basta no MVP; sem sincronização.
3. **Divisão igual** entre os participantes de cada gasto cobre ~90% dos casos; divisão por valor fica para depois.

**Resposta:** "Quero apenas algo simples para completar a atividade da faculdade."
**Efeito:** o escape hatch do office-hours foi acionado (usuário pediu objetividade): premissas aceitas como estão e a sessão pulou direto para as alternativas, escolhendo a mais simples.

## Alternativas apresentadas

| | Abordagem | Esforço | Risco |
|---|---|---|---|
| **A** | **Página única HTML+JS + localStorage** (mínima) | P | Baixo |
| B | React + Node/Express + SQLite, com contas por morador (arquitetura ideal) | G | Médio |
| C | Planilha Google + Apps Script que calcula o acerto (lateral) | P | Médio |

**Escolha:** A — atende o objetivo (atividade de curso, simples, demonstrável em minutos).

## Resumo dos sinais observados

- Problema real e próprio (dividir contas de república).
- Gosto pela simplicidade: cortou cadastro, backend e escopo extra.
- Foco em entregar algo demonstrável.
