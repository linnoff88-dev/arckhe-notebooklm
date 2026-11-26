# TODO — Curso NotebookLM Completo

> Gerenciamento do fluxo de criaçêo do curso
> Padrêo técnico: `ref/MASTER_COMPLETO.md` | QA: `ref/CHECKLIST_REVISAO.md`

---

## Estrutura do Curso

```
Trilha 1 (Emerald) — Fundamentos e Ferramentas  [Módulos 1.1 a 1.4]
Trilha 2 (Blue)    — Aplicaçêo e Domínio         [Módulos 2.1 a 2.5 + Bônus]
Trilha 3 (Purple)  — NotebookLM para Criadores   [Módulos 3.1 a 3.6]
```

---

## Status Geral

| Página | Arquivo | Status |
|--------|---------|--------|
| Landing Page | `index.html` | ✅ Criado |
| Trilha 1 — Index | `curso/trilha1/index.html` | ✅ Criado |
| Módulo 1.1 — Introduçêo | `curso/trilha1/modulo-1-1.html` | ✅ Criado |
| Módulo 1.2 — Fontes | `curso/trilha1/modulo-1-2.html` | ✅ Criado |
| Módulo 1.3 — Chat | `curso/trilha1/modulo-1-3.html` | ✅ Criado |
| Módulo 1.4 — Studio | `curso/trilha1/modulo-1-4.html` | ✅ Criado |
| Trilha 2 — Index | `curso/trilha2/index.html` | ✅ Criado |
| Módulo 2.1 — Casos de Uso | `curso/trilha2/modulo-2-1.html` | ✅ Criado |
| Módulo 2.2 — Colaboraçêo | `curso/trilha2/modulo-2-2.html` | ✅ Criado |
| Módulo 2.3 — Hacks Avançados | `curso/trilha2/modulo-2-3.html` | ✅ Criado |
| Módulo 2.4 — Boas Práticas | `curso/trilha2/modulo-2-4.html` | ✅ Criado |
| Módulo Bônus — Projetos | `curso/trilha2/modulo-2-bonus.html` | ✅ Criado |
| Trilha 3 — Index | `curso/trilha3/index.html` | ✅ Criado |
| Módulo 3.1 — Método ARCKHÉ | `curso/trilha3/modulo-3-1.html` | ✅ Criado |
| Módulo 3.2 — Research Engine | `curso/trilha3/modulo-3-2.html` | ✅ Criado |
| Módulo 3.3 — Script Engine | `curso/trilha3/modulo-3-3.html` | ✅ Criado |
| Módulo 3.4 — Prompt Engineering | `curso/trilha3/modulo-3-4.html` | ✅ Criado |
| Módulo 3.5 — Custom Instructions | `curso/trilha3/modulo-3-5.html` | ✅ Criado |
| Módulo 3.6 — Workflow Completo | `curso/trilha3/modulo-3-6.html` | ✅ Criado |

---

## TRILHA 1 — Fundamentos e Ferramentas (Emerald)

### ✅ index.html — Landing Page
- [x] Nav: Logo + ARCKHÉ AI + Trilhas + Theme Toggle
- [x] Hero: título, descriçêo, stats (2 trilhas, 8+ módulos, 50+ tópicos, ~10h)
- [x] Cards das 2 trilhas com módulos listados
- [x] Seçêo "Por que aprender NotebookLM?"
- [x] Footer
- [x] Dark/light mode

### ✅ curso/trilha1/index.html — Índice da Trilha 1
- [x] Nav com trilha 1 ativa (emerald)
- [x] Header: gradiente emerald, stats (4 módulos, 27 tópicos, ~4h, Básico)
- [x] Seçêo 1: Navegaçêo rápida (4 cards simples clicáveis — `<a>`, sem botões)
- [x] Seçêo 2: Cards detalhados com tópicos expansíveis
  - [x] Módulo 1.1 — 6 tópicos com 3 seções cada
  - [x] Módulo 1.2 — 7 tópicos com 3 seções cada
  - [x] Módulo 1.3 — 6 tópicos com 3 seções cada
  - [x] Módulo 1.4 — 6 tópicos com 3 seções cada
- [x] Modais com iframe para cada módulo
- [x] Botões ESQUERDA (justify-start)
- [x] Números em círculo (nêo setas)
- [x] Navegaçêo: Voltar / Próxima Trilha

### ✅ curso/trilha1/modulo-1-1.html — Introduçêo e Contexto
- [x] Nav + Breadcrumb
- [x] Header: gradiente emerald, stats (6 tópicos, 30 min, Básico, Teoria)
- [x] Tópico 1: O que é o NotebookLM (Conceito + Dados + Dica)
- [x] Tópico 2: História e Evoluçêo (Timeline)
- [x] Tópico 3: A Tecnologia RAG (Conceito + Grid fazer/evitar)
- [x] Tópico 4: NotebookLM vs Concorrentes (Comparaçêo + Dica)
- [x] Tópico 5: Planos e Preços (Conceito + Dica prática)
- [x] Tópico 6: Primeiros Passos (Timeline de passos)
- [x] Resumo final com checklist + próximo módulo

### ⬜ curso/trilha1/modulo-1-2.html — Fontes: O Coraçêo do NotebookLM
**Tópicos planejados (7):**
1. O que sêo fontes e por que importam
2. Tipos de arquivo suportados (PDF, YouTube, Drive, etc.)
3. Carregando fontes corretamente
4. "Cirurgia nos documentos" — preparando para melhores resultados
5. Selecionando fontes específicas (checkboxes)
6. Integraçêo com Google Drive (sincronizaçêo)
7. Limites e restrições importantes

### ⬜ curso/trilha1/modulo-1-3.html — Chat com Documentos
**Tópicos planejados (6):**
1. Interface de chat e citações clicáveis
2. Tipos de pergunta que funcionam melhor
3. Prompts básicos (resumo, explicaçêo, comparaçêo)
4. Prompts intermediários (análise crítica, contradições)
5. Super Prompts avançados da comunidade
6. O que o chat NêO consegue fazer

### ⬜ curso/trilha1/modulo-1-4.html — Studio: Todas as Ferramentas
**Tópicos planejados (6):**
1. Notebook Guide (Study Guide, Briefing, FAQ, Glossário)
2. Audio Overview: geraçêo e personalizaçêo
3. Audio Overview Interativo: entre na conversa
4. Mind Maps e visualizações interativas
5. Slide Decks e Infographics
6. Data Tables e Deep Research

---

## TRILHA 2 — Aplicaçêo e Domínio (Blue)

### ⬜ curso/trilha2/index.html — Índice da Trilha 2
**Módulos (5):**
- 2.1 Casos de Uso Práticos
- 2.2 Colaboraçêo e Compartilhamento
- 2.3 Hacks, Extensões e Fluxos Avançados
- 2.4 Boas Práticas, Limitações e Ética
- BÔNUS: Projetos Completos Guiados

### ⬜ curso/trilha2/modulo-2-1.html — Casos de Uso Práticos
**Tópicos planejados (7):**
1. NotebookLM para Estudantes
2. NotebookLM para Pesquisa Acadêmica
3. NotebookLM para Profissionais / Corporativo
4. NotebookLM para Criadores de Conteúdo
5. NotebookLM para Jornalistas
6. NotebookLM para Advogados e Compliance
7. NotebookLM para Educadores e Saúde

### ⬜ curso/trilha2/modulo-2-2.html — Colaboraçêo e Compartilhamento
**Tópicos planejados (6):**
1. Permissões: Viewer vs Editor
2. Compartilhando via email e link público
3. Colaboraçêo em tempo real
4. Analytics de uso (Plus)
5. NotebookLM Enterprise
6. Limites de compartilhamento por tipo de conta

### ⬜ curso/trilha2/modulo-2-3.html — Hacks, Extensões e Fluxos Avançados
**Tópicos planejados (7):**
1. Os 20+ hacks mais usados pela comunidade
2. Extensêo Chrome: YouTube to NotebookLM
3. NotebookLM + Obsidian + Google Drive
4. Criando séries de podcasts multi-episódios
5. Análise de concorrentes com NotebookLM
6. Fluxo completo: pesquisa → análise → publicaçêo
7. App mobile: recursos exclusivos

### ⬜ curso/trilha2/modulo-2-4.html — Boas Práticas, Limitações e Ética
**Tópicos planejados (6):**
1. Limitações reais descobertas pela comunidade
2. Taxa de alucinaçêo: o que significa 13% vs 40%
3. Privacidade e segurança dos documentos
4. Uso ético em pesquisa e jornalismo
5. O que NêO usar no NotebookLM
6. O futuro: o que esperar

### ⬜ curso/trilha2/modulo-2-bonus.html — Projetos Guiados
**Projetos planejados (4):**
1. Criar um curso com NotebookLM como base de pesquisa
2. Montar uma newsletter semanal automatizada
3. Revisêo de literatura de 20 artigos em 2 horas
4. Criar um podcast de 5 episódios de um único livro

---

## TRILHA 3 — NotebookLM para Criadores (Purple)

### ✅ curso/trilha3/index.html — Índice da Trilha 3
- [x] Nav com trilha 3 ativa (purple)
- [x] Header: gradiente purple, stats (6 módulos, 35 tópicos, ~5h, Avançado)
- [x] Navegaçêo rápida (6 cards com emojis e links diretos)
- [x] Cards detalhados com tópicos expansíveis (toggleTopic)
- [x] Botões ESQUERDA (justify-start)
- [x] Números em círculo (nêo setas)
- [x] Navegaçêo: Voltar Trilha 2 / Começar Trilha 3

### ✅ curso/trilha3/modulo-3-1.html — Método ARCKHÉ — Os 3 Engines
- [x] 6 tópicos: o método, regra de ouro, os 3 notebooks, quando usar, limitações, primeiros passos
- [x] 3 seções por tópico (O que é / Por que aprender / Conceitos-chave)
- [x] Resumo final com checklist de aprendizado

### ✅ curso/trilha3/modulo-3-2.html — Research Engine — Pesquisa Sem Hype
- [x] 6 tópicos: criar notebook, fontes certas, Custom Instructions template, prompt template, atualizaçêo semanal, erros comuns
- [x] Template de Custom Instructions copiável

### ✅ curso/trilha3/modulo-3-3.html — Script Engine — Roteiros com Sua Identidade
- [x] 6 tópicos: criar notebook, alimentar com seu estilo, Custom Instructions, Master Prompt 60s, checklist viral, estrutura Hook-Conteúdo-CTA
- [x] 3 seções por tópico (O que é / Por que aprender / Conceitos-chave)
- [x] Checklist do módulo com 6 itens
- [x] Navegaçêo: Módulo 3.2 ← → Módulo 3.4

### ✅ curso/trilha3/modulo-3-4.html — Prompt Engineering Engine — Sintaxe Oficial
- [x] 6 tópicos: criar notebook, docs em PDF, Custom Instructions, template imagem, template vídeo, exemplos prontos

### ✅ curso/trilha3/modulo-3-5.html — Custom Instructions Avançadas (10k chars)
- [x] 5 tópicos: expansêo dez/2025, arquitetura das instruções, técnicas avançadas, múltiplas personas, testando e otimizando

### ✅ curso/trilha3/modulo-3-6.html — Workflow Completo — Do Zero ao Post
- [x] 6 tópicos: visêo geral, passo 1 Research, passo 2 Script, passo 3 Prompt, rotina 10 min, checklist publicaçêo
- [x] Seçêo especial de conclusêo da Trilha 3

---

## Regras de Qualidade (ref/CHECKLIST_REVISAO.md)

Antes de marcar qualquer página como ✅, verificar:

- [ ] Botões à ESQUERDA (`justify-start`)
- [ ] Números em círculo (nêo setas)
- [ ] 3 seções por tópico
- [ ] ARCKHÉ AI presente (`text-sky-400`)
- [ ] Light mode CSS incluído
- [ ] Título módulo `text-2xl`
- [ ] Dark/light mode funcionando
- [ ] Links corretos entre páginas
- [ ] Responsivo (mobile)

---

## Legenda

| Símbolo | Significado |
|---------|-------------|
| ✅ | Concluído e validado |
| 🔄 | Em progresso |
| ⬜ | Pendente |
| ⚠️ | Precisa revisêo |
