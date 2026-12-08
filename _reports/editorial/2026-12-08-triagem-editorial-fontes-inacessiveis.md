# Triagem editorial — 8 de dezembro de 2026

## Escopo e método

Consulta à branch `main`, leitura integral da política editorial e da metodologia pública, inventário de 58 arquivos em `_drafts/` e conferência dos relatórios existentes. Esta execução aprofundou a triagem dos sete rascunhos mais recentes listados abaixo. Não foi possível abrir as páginas das fontes externas no ambiente de consulta: as tentativas de acesso retornaram erro de acesso interno. Portanto, nenhuma fonte primária é declarada como verificada nesta execução.

A política exige nota mínima de 85/100 **e** aprovação de todos os controles eliminatórios. Fonte primária inacessível implica retenção, mesmo quando a pontuação provisória seja alta.

## Decisões

| Rascunho | Evidências /30 | Precisão /20 | Relevância /15 | Editorial /10 | Ética /10 | Técnica /15 | Total | Decisão |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| `2026-12-02-diversidade-cerebral-no-autismo...` | 18 | 17 | 14 | 9 | 10 | 11 | 79 | RETIDO — artigo integral não conferido; mantém decisão anterior |
| `2026-12-02-literatura-infantil-e-saude-mental...` | 17 | 14 | 12 | 7 | 9 | 10 | 69 | REJEITADO como duplicata editorial: pauta já publicada em 04/12/2026; não acrescenta contribuição distinta |
| `2026-12-03-autism-8c7f52b3.md` | 18 | 15 | 15 | 8 | 9 | 10 | 75 | RETIDO — fonte PubMed/DOI não abriu; conteúdo é revisão ampla e exige leitura integral, além de checagem das alegações sobre intervenções e prognóstico |
| `2026-12-04-escolas-seletivas...` | 16 | 13 | 12 | 7 | 9 | 10 | 67 | RETIDO — rascunho depende de matéria secundária e de estudo original não identificado; percentuais e alegações sobre saúde mental não verificáveis |
| `2026-12-04-politicas-publicas-e-acessibilidade...` | 17 | 13 | 14 | 8 | 10 | 10 | 72 | RETIDO — página da Fiocruz e fonte primária dos dados IBGE não puderam ser abertas; números e recorte estatístico precisam ser confirmados |
| `2026-12-04-screen-use-and-academic-problems...` | 18 | 15 | 14 | 8 | 10 | 10 | 75 | RETIDO — registro PubMed e artigo original inacessíveis; amostra, análise de interação e estimativas não confirmadas |
| `2026-12-04-the-development-of-a-standardised-toolkit...` | 18 | 15 | 13 | 8 | 10 | 10 | 74 | RETIDO — DOI e artigo original inacessíveis; desenho, participantes e resultados do piloto não conferidos |
| `2026-12-01-safety-of-benchmark-selected-large-language-models...` | 17 | 13 | 14 | 8 | 10 | 9 | 71 | RETIDO — estudo de segurança clínica de IA; fonte original inacessível e risco alto exige checagem integral dos cenários, avaliadores e falhas |
| `2026-12-01-sodium-butyrate-ameliorates-adhd-like-behaviors...` | 18 | 15 | 11 | 8 | 10 | 10 | 72 | RETIDO — pesquisa pré-clínica; fonte original inacessível. Não há base para extrapolar resultados animais a pessoas ou sugerir suplementação |

As notas são avaliações editoriais provisórias dos textos e da rastreabilidade apresentada nos próprios rascunhos; não representam validação dos resultados científicos.

## Controles eliminatórios

- Fonte primária efetivamente aberta e conferida: **falhou** nos sete rascunhos retidos nesta triagem.
- Correspondência integral entre métodos, população, resultados e limitações: **não demonstrada** quando a fonte original não abriu.
- Ausência de extrapolação clínica: sinalizada como correção necessária especialmente no rascunho sobre butirato e no estudo de IA clínica.
- Duplicidade: confirmada editorialmente para a segunda versão da pauta de livros infantis, já publicada em 04/12/2026.
- Direitos autorais e privacidade: nenhuma violação identificada no texto disponível; isso não substitui a checagem das fontes.

## Correções e encaminhamentos

1. Não mover nenhum dos rascunhos retidos para `_posts/`.
2. Manter a retenção dos textos sobre neuroimagem no autismo, revisão geral sobre autismo, escolas seletivas, acessibilidade, uso de telas, ferramenta de supervisão, IA clínica e butirato.
3. A versão duplicada da seleção de livros não deve ser publicada. O artigo já existente é a referência editorial vigente.
4. Reavaliar os retidos somente quando as fontes primárias e, quando pertinente, materiais suplementares estiverem acessíveis e forem efetivamente conferidos.
5. Os demais rascunhos sem relatório individual não foram aprovados por esta triagem. Permanecem pendentes de avaliação; não se presume aprovação nem rejeição.

## Integração e publicação

- Branch: `editorial/triagem-2026-12-08`
- PR: a registrar após abertura.
- Build/testes/deploy: pendentes nesta etapa.
- Nenhum artigo foi publicado nesta execução.

## Limitação operacional

O ambiente de consulta retornou erros ao abrir os domínios externos testados (Fiocruz, IBGE, PubMed e The Conversation). Não foi possível confirmar DOI, eventuais correções/retratações ou conteúdo integral dessas fontes. Não se declara checagem que não ocorreu.
