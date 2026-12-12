---
id: UA-ALI-MACRO
status: rascunho
deriva_de: [01-requisitos-funcionais/02-alimentacao/capacidades/macros-por-membro, 01-requisitos-funcionais/04-assistente-ia]
afeta: [api-agente]
atualizado: 2026-12-12
---

# uso-via-assistente — macros-por-membro

Dado de **saúde** e de **dependente**: o registro de auditoria minimiza os valores (`RN-IA-LIMITES-010`). Ações sobre um dependente só para o responsável (`RN-IA-LIMITES-008`); entre adultos não há restrição: o assistente lê e altera a meta de outro adulto com as permissões de quem pede (decidido em 2026-12-07, PQ-028; `RN-IA-LIMITES-009`, `RN-ALI-MACRO-007`).

## Ferramentas

| Ferramenta | Tipo | O que faz | Quem pode usar | Confirmação | Requisitos |
|---|---|---|---|---|---|
| `get_member_macro_targets` | query | Meta vigente do membro-alvo; com `include_history`, as versões anteriores | qualquer adulto (a própria ou de outro adulto); responsável (dependente); dependente com conta (a própria) | nenhuma | RF-ALI-MACRO-003, -008 |
| `set_member_macro_targets` | command | Define ou altera a meta em gramas (cada macro opcional, ao menos um) ou por calorias e % (soma 100%) | qualquer adulto (a própria ou de outro adulto); responsável (dependente) | nenhuma | RF-ALI-MACRO-001, -002, -004, -006 |
| `calculate_suggested_macro_targets` | query | Calcula a meta sugerida de um adulto a partir do objetivo, ritmo e dados pessoais, sem salvar (decidido em 2026-12-12, ALI-P-24) | qualquer adulto (a própria ou de outro adulto); nunca para dependente | nenhuma | RF-ALI-MACRO-010, -012 |
| `delete_member_macro_targets` | command | Remove a meta | qualquer adulto (a própria ou de outro adulto); responsável (dependente) | simples | RF-ALI-MACRO-005 |

Não há delegação: um adulto usa as mesmas ferramentas sobre a meta de outro adulto (`RF-ALI-MACRO-006`).

## Exemplos de pedidos

| Pedido do usuário | Comportamento esperado |
|---|---|
| "Define minha meta: 160 g de proteína, 300 de carbo e 70 de gordura" | `set_member_macro_targets` no próprio membro; mostra o cartão com as calorias derivadas e o aviso de que não substitui profissional de saúde. |
| "Define a meta de proteína da Lia em 30 g" | Qualquer adulto: `set_member_macro_targets(member=Lia, protein=30)`. Dependente com conta pedindo para outro membro: explica que ele só gerencia a própria meta. |
| "Qual a meta da Marina?" | Se Marina é adulta: `get_member_macro_targets(member=Marina)` e mostra os valores (decidido em 2026-12-07, PQ-028). Se é dependente: mostra os valores a qualquer adulto; a outro dependente, explica que não pode ver. |
| "Quero perder 4 kg, qual deveria ser minha meta?" | `calculate_suggested_macro_targets`; pergunta só o que falta (ritmo em % do peso, gasto em repouso informado ou calculado, nível de atividade, altura); mostra a conta e o aviso; salva com `set_member_macro_targets` só depois de "Usar esta meta". |
| "Muda minha meta pra 1.800 kcal, 40% carbo" | Pergunta como fica o restante (proteína e gordura) até somar 100%; depois `set_member_macro_targets`. |
| "Calcula a meta da Lia" | Explica que o app não calcula metas de dependentes (`RN-ALI-MACRO-004`). |
| "Tira a minha meta" | Confirmação simples; `delete_member_macro_targets`. |
| "Quanto eu aumentei minha proteína esse ano?" | `get_member_macro_targets(include_history=true)` e resume as versões. |

## Permissões e limites

- Sem membro-alvo explícito, o alvo é o próprio usuário. Nomes ambíguos: o assistente pergunta qual membro.
- Dependente com conta vinculada: `get_member_macro_targets`, `set_` e `delete_` só da própria meta (decidido em 2026-12-07, PQ-026; revisto em 2026-12-08).
- Adultos veem e alteram a meta de outros adultos (decidido em 2026-12-07, PQ-028).
- O assistente não sugere nem calcula metas ("quanto uma criança deveria comer") como recomendação nutricional; explica que não substitui profissional de saúde (decidido em 2026-12-12, ALI-P-15).

## O que não é feito pelo assistente

- Definir ou ler a meta de um **dependente** quando o usuário do chat é outro dependente.
- Recomendar valores de macros.

## Critérios de aceite

```gherkin
Cenário: Responsável define meta do dependente
  Dado que o usuário do chat é adulto da família da Lia
  Quando pede "meta de proteína da Lia: 30 g"
  Então o assistente chama set_member_macro_targets com a Lia como alvo e confirma o resultado

Cenário: Adulto sem papel de administrador
  Dado que o usuário do chat é "Marina", adulta sem papel de administrador
  Quando pede "meta de proteína da Lia: 30 g"
  Então o assistente chama set_member_macro_targets com a Lia como alvo, como para qualquer adulto

Cenário: Meta de outro adulto
  Dado que o usuário do chat é "Guilherme"
  Quando pede "qual a meta de proteína da Marina?" e Marina é adulta
  Então o assistente chama get_member_macro_targets com a Marina como alvo e informa os valores (decidido em 2026-12-07, PQ-028)
```
