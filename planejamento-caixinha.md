# Caixinha — Planejamento do Produto

**Status:** aprovado · **Modo:** Builder (aprendizado) · **Origem:** sessão GStack `/office-hours`

## 1. Problema

Em repúblicas, cada morador paga contas diferentes (mercado, luz, internet, gás). No fim do mês ninguém sabe ao certo quem deve quanto a quem, e o acerto vira discussão ou planilha confusa.

## 2. Proposta

Uma página web que registra os gastos da casa e, com **um clique**, mostra o menor número de transferências (Pix) para zerar as contas de todos. Sem cadastro, sem instalar nada.

## 3. Usuário

Quem organiza as contas da república (normalmente um morador), usando o próprio celular ou computador.

## 4. Premissas

1. A dor principal é o acerto no fim do mês.
2. Um único aparelho basta no MVP (sem sincronização).
3. Divisão igual entre os participantes de cada gasto.

## 5. Escopo do MVP

**Dentro**
- Cadastrar moradores (nome).
- Lançar gasto: descrição, valor, quem pagou, quem participa (padrão: todos).
- Lista de gastos com opção de excluir.
- Saldo de cada morador (pagou − deveria pagar).
- Botão **"Acertar contas"**: lista mínima de transferências ("Ana → João: R$ 40,00").
- Botão "Novo mês" (limpa os gastos, mantém moradores).
- Dados salvos em `localStorage`.

**Fora (por enquanto)**
- Login, contas, sincronização entre aparelhos.
- Divisão por valor ou porcentagem.
- Foto de cupom, integração Pix, notificações.

## 6. Abordagem escolhida

**A — Página única HTML + CSS + JavaScript puro**, sem frameworks e sem backend.

Alternativas descartadas: B (React + Node + SQLite) pelo esforço; C (Google Sheets + Apps Script) por depender de conta Google.

## 7. Modelo de dados

```js
{
  moradores: [{ id, nome }],
  gastos: [{ id, descricao, valor, pagouId, participantesIds: [], data }]
}
```

## 8. Algoritmo de acerto

1. Para cada gasto: soma `valor` ao saldo de quem pagou e subtrai `valor / participantes` de cada participante.
2. Separa devedores (saldo < 0) e credores (saldo > 0).
3. Ordena ambos por valor e casa o maior devedor com o maior credor, transferindo o mínimo entre os dois; repete até zerar.
4. Trabalha em centavos (inteiros) para evitar erro de arredondamento.

## 9. Telas

1. **Moradores** — campo de nome + lista.
2. **Gastos** — formulário + lista do mês.
3. **Acerto** — saldos e transferências sugeridas.

## 10. Casos de borda

- Gasto sem participantes → bloquear envio.
- Valor zero ou negativo → bloquear.
- Excluir morador com gastos → impedir ou avisar.
- Divisão com centavos sobrando (ex.: R$ 10 / 3) → o centavo restante fica com o primeiro participante.

## 11. Plano de entrega

| Etapa | Entrega |
|---|---|
| 1 | `index.html` com as 3 seções e o CSS básico |
| 2 | Cadastro de moradores e gastos + `localStorage` |
| 3 | Cálculo de saldos e acerto mínimo |
| 4 | Testes manuais dos casos de borda e publicação no GitHub Pages |

## 12. Critério de sucesso

Os moradores lançam os gastos de um mês real e, ao final, fazem o acerto só com as transferências que o app sugerir.

## 13. Tarefa (próximo passo)

Criar o `index.html` com o formulário de gastos e testar com os gastos da última semana da república.
