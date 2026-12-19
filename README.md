# P1 — Análise de Viabilidade de IA para Atendimento Estudantil

## Resumo do Caso
Uma instituição de ensino digital recebe milhares de mensagens mensais de estudantes tratando de temas como matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas. A direção solicitou uma análise técnica fundamentada antes de autorizar qualquer desenvolvimento com inteligência artificial.

## Objetivo do Projeto
Avaliar, com base em análise de tarefas, experimentação controlada de prompts, critérios de qualidade e análise de riscos éticos/legais (LGPD), **onde, como e sob quais condições** a inteligência artificial deve — ou não deve — ser utilizada no atendimento estudantil, comparando-a com alternativas mais simples.

## Estrutura dos Arquivos
- `README.md` — Visão geral do projeto, instruções e links principais.
- `MEMORANDO_TECNICO.md` — Documento técnico principal com a análise completa, evidências dos testes, riscos e recomendação final.
- `experimentos/` — Prompts protótipos, casos de teste fictícios e registros das execuções realizadas no Gemini.

## Ferramentas Utilizadas
- **Google Gemini** (interface web) para execução dos prompts protótipos com casos fictícios.
- **Git / GitHub** para controle de versão e registro incremental dos marcos (`p1-basico`, `p1-intermediario`, `p1-avancado`).

## Como Reproduzir os Testes
1. Acesse os arquivos na pasta `experimentos/`.
2. Copie o prompt da versão correspondente (ex.: `experimentos/prompt_v1_basico.md`).
3. Execute no Google Gemini utilizando exclusivamente as mensagens fictícias fornecidas (nunca utilize dados reais de estudantes).
4. Compare as saídas obtidas com os critérios de avaliação descritos em `MEMORANDO_TECNICO.md`.

## Links
- [Memorando Técnico](./MEMORANDO_TECNICO.md)
- Vídeo de apresentação: *(a ser adicionado ao final do projeto)*

## Autor
- **Cleber dos Santos**
