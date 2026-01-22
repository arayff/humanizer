# Humanizador

Uma skill do Claude Code que remove sinais de texto gerado por IA, fazendo-o soar mais natural e humano.

## Instalação

### Recomendado (clonar diretamente no diretório de skills do Claude Code)

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/arayff/humanizer.git ~/.claude/skills/humanizer
```

### Instalação/atualização manual (apenas o arquivo da skill)

Se você já tem este repositório clonado (ou baixou `SKILL-pt-BR.md`), copie o arquivo da skill para o diretório de skills do Claude Code:

```bash
mkdir -p ~/.claude/skills/humanizer-pt-br
cp SKILL-pt-BR.md ~/.claude/skills/humanizer-pt-br/
```

## Uso

No Claude Code, invoque a skill:

```
/humanizer-pt-br

[cole seu texto aqui]
```

Ou peça ao Claude para humanizar o texto diretamente:

```
Por favor, humanize este texto: [seu texto]
```

## Visão Geral

Baseado no guia ["Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) da Wikipedia, mantido pelo WikiProject AI Cleanup. Este guia abrangente vem de observações de milhares de instâncias de texto gerado por IA.

### Insight Chave da Wikipedia

> "LLMs usam algoritmos estatísticos para adivinhar o que deve vir a seguir. O resultado tende para o resultado estatisticamente mais provável que se aplica à maior variedade de casos."

## 24 Padrões Detectados (com Exemplos Antes/Depois)

### Padrões de Conteúdo

| # | Padrão | Antes | Depois |
|---|---------|--------|-------|
| 1 | **Inflação de significância** | "marcando um momento crucial na evolução de..." | "foi estabelecido em 1989 para coletar estatísticas regionais" |
| 2 | **Name-dropping de notabilidade** | "citado no NYT, BBC, FT e The Hindu" | "Em uma entrevista de 2024 ao NYT, ela argumentou..." |
| 3 | **Análises superficiais com -ndo** | "simbolizando... refletindo... mostrando..." | Remover ou expandir com fontes reais |
| 4 | **Linguagem promocional** | "aninhada dentro da região de tirar o fôlego" | "é uma cidade na região de Gonder" |
| 5 | **Atribuições vagas** | "Especialistas acreditam que desempenha um papel crucial" | "de acordo com uma pesquisa de 2019 por..." |
| 6 | **Desafios formulaicos** | "Apesar dos desafios... continua a prosperar" | Fatos específicos sobre desafios reais |

### Padrões de Linguagem

| # | Padrão | Antes | Depois |
|---|---------|--------|-------|
| 7 | **Vocabulário de IA** | "Adicionalmente... testemunho... panorama... mostrando" | "também... permanecem comuns" |
| 8 | **Evitação de cópula** | "serve como... apresenta... possui" | "é... tem" |
| 9 | **Paralelismos negativos** | "Não é apenas X, é Y" | Declare o ponto diretamente |
| 10 | **Regra de três** | "inovação, inspiração e insights" | Use número natural de itens |
| 11 | **Ciclagem de sinônimos** | "protagonista... personagem principal... figura central... herói" | "protagonista" (repita quando mais claro) |
| 12 | **Faixas falsas** | "do Big Bang à matéria escura" | Liste os tópicos diretamente |

### Padrões de Estilo

| # | Padrão | Antes | Depois |
|---|---------|--------|-------|
| 13 | **Uso excessivo de travessão** | "instituições—não o povo—mas isso continua—" | Use vírgulas ou pontos |
| 14 | **Uso excessivo de negrito** | "**OKRs**, **KPIs**, **BMC**" | "OKRs, KPIs, BMC" |
| 15 | **Listas inline-header** | "**Desempenho:** Desempenho melhorou" | Converter para prosa |
| 16 | **Cabeçalhos em Title Case** | "Negociações Estratégicas E Parcerias" | "Negociações estratégicas e parcerias" |
| 17 | **Emojis** | "🚀 Fase de Lançamento: 💡 Insight Chave:" | Remover emojis |
| 18 | **Aspas curvas** | `disse "o projeto"` | `disse "o projeto"` |

### Padrões de Comunicação

| # | Padrão | Antes | Depois |
|---|---------|--------|-------|
| 19 | **Artefatos de chatbot** | "Espero que isso ajude! Me avise se..." | Remover inteiramente |
| 20 | **Isenções de corte** | "Embora os detalhes sejam limitados nas fontes disponíveis..." | Encontre fontes ou remova |
| 21 | **Tom bajulador** | "Ótima pergunta! Você está absolutamente certo!" | Responda diretamente |

### Enchimento e Evasivas

| # | Padrão | Antes | Depois |
|---|---------|--------|-------|
| 22 | **Frases de enchimento** | "A fim de", "Devido ao fato de que" | "Para", "Porque" |
| 23 | **Evasivas excessivas** | "poderia potencialmente possivelmente" | "pode" |
| 24 | **Conclusões genéricas** | "O futuro parece brilhante" | Planos ou fatos específicos |

## Exemplo Completo

**Antes (Som de IA):**
> A nova atualização de software serve como um testemunho do compromisso da empresa com a inovação. Além disso, proporciona uma experiência de usuário perfeita, intuitiva e poderosa—garantindo que os usuários possam realizar seus objetivos de forma eficiente. Não é apenas uma atualização, é uma revolução em como pensamos sobre produtividade. Especialistas da indústria acreditam que isso terá um impacto duradouro em todo o setor, destacando o papel crucial da empresa no panorama tecnológico em evolução.

**Depois (Humanizado):**
> A atualização de software adiciona processamento em lote, atalhos de teclado e modo offline. O feedback inicial dos testadores beta foi positivo, com a maioria relatando conclusão de tarefas mais rápida.

## Referências

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) - Fonte primária
- [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup) - Organização mantenedora

## Histórico de Versões

- **2.1.1** - Versão em português brasileiro criada
- **2.1.1** - Corrigido exemplo do padrão #18 (aspas curvas vs aspas retas)
- **2.1.0** - Adicionados exemplos antes/depois para todos os 24 padrões
- **2.0.0** - Reescrita completa baseada no conteúdo bruto do artigo da Wikipedia
- **1.0.0** - Lançamento inicial

## Licença

MIT
