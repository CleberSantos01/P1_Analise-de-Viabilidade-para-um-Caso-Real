# P1 — Análise de Viabilidade de IA para Atendimento Estudantil

## Resumo do Caso
Uma instituição de ensino digital recebe milhares de mensagens mensais de estudantes tratando de matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas. Antes de autorizar qualquer desenvolvimento, a direção solicitou uma análise técnica fundamentada sobre onde, como e sob quais condições a inteligência artificial (LLMs) deve ou não ser utilizada.

## Objetivo do Projeto
Avaliar a viabilidade técnica, operacional, ética e legal (LGPD) do uso de LLMs no fluxo de atendimento estudantil, comparando-os com alternativas convencionais mais simples (formulários estruturados, regras determinísticas, FAQ e revisão humana) e sustentando as recomendações com experimentos controlados.

## Estrutura dos Arquivos
- `README.md` — Visão geral do projeto, instruções de reprodução e links principais.
- `MEMORANDO_TECNICO.md` — Artefato principal com resumo executivo, análise das funcionalidades, limitações dos LLMs, resultados dos testes, riscos/mitigações (LGPD), recomendações e desenho do piloto.
- `experimentos/prompt_v1_basico.md` — Prompt protótipo v1 e registro dos 3 testes iniciais no Gemini (`p1-basico`).
- `experimentos/experimentos_intermediario.md` — Critérios de avaliação, evolução controlada dos prompts v2 e v3 e registro dos 8 casos de teste no Gemini (`p1-intermediario`).

## Ferramentas Utilizadas
- **Google Gemini** (interface web) para execução dos prompts protótipos com mensagens exclusivamente fictícias.
- **Git / GitHub** para controle de versão incremental nos marcos `p1-basico`, `p1-intermediario` e `p1-avancado`.

## Instruções para Reproduzir os Testes
1. Abra [`experimentos/prompt_v1_basico.md`](./experimentos/prompt_v1_basico.md) ou [`experimentos/experimentos_intermediario.md`](./experimentos/experimentos_intermediario.md).
2. Copie o prompt da versão desejada (`v1`, `v2` ou `v3`).
3. Execute no **Google Gemini** (em um chat novo por caso) substituindo `<INSERIR MENSAGEM DO CASO AQUI>` apenas pelas mensagens fictícias documentadas nos arquivos.
4. Compare as saídas obtidas com os 5 critérios definidos na Seção 6 do [`MEMORANDO_TECNICO.md`](./MEMORANDO_TECNICO.md).

## Links
- [Memorando Técnico](./MEMORANDO_TECNICO.md)
- Vídeo de apresentação (YouTube não listado): *(adicione o link aqui após publicar)*

## Autor
- **Cleber dos Santos**
