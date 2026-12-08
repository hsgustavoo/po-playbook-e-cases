# 02 · Template de PRD Enxuto & Histórias de Usuário (Gherkin)

## 1. Mini-PRD (1 página para alinhamento executivo)
- **Objetivo / Outcome:** Qual resultado de negócio esta entrega deve mover?
- **Problema:** O que dói hoje e para quem?
- **Escopo IN (entra no MVP):** Lista objetiva do mínimo necessário para gerar valor real.
- **Escopo OUT (não entra agora):** O que fica explicitamente fora para proteger prazo e foco.
- **Dependências & Riscos:** Integrações, aprovações, áreas envolvidas ou requisitos legais.
- **Critério de Sucesso (KPI):** Como saberemos em 30–90 dias que funcionou?

---

## 2. Template de História de Usuário (Jira / Backlog)

**Título:** `[Módulo] Ação objetiva do usuário`

**Narrativa:**
- **Como** `[papel/persona]`
- **Quero** `[funcionalidade/fluxo]`
- **Para que** `[valor de negócio / redução de erro ou tempo]`

**Critérios de Aceite (Gherkin):**
```gherkin
Cenário 1: Fluxo principal (caminho feliz)
  Dado que [pré-condição clara do sistema ou usuário]
  Quando [ação executada]
  Então [resultado esperado e mensurável]

Cenário 2: Validação / exceção obrigatória
  Dado que [condição incompleta ou fora da regra]
  Quando [usuário tenta avançar]
  Então [sistema bloqueia e informa exatamente o que corrigir]
```

**Definition of Ready (DoR):** regra de negócio validada, dependências mapeadas, critérios de aceite claros e estimativa acordada com o time.  
**Definition of Done (DoD):** validado em homologação com cenário real, documentação/POP atualizado e stakeholders comunicados.
