# Memorando Técnico — Análise de Viabilidade de IA no Atendimento Estudantil

**Para:** Direção da Instituição de Ensino Digital  
**Autor:** Cleber dos Santos  
**Status:** Em desenvolvimento — Nível Básico (`p1-basico`)

---

## 1. Decomposição da Proposta (Visão Geral das Atividades)

A proposta inicial da instituição prevê seis atividades no fluxo de atendimento. Antes de avaliar o uso de modelos de linguagem (LLMs), cada atividade foi decomposta segundo sua natureza predominante:

| Atividade Proposta | Natureza Predominante | Observação Inicial |
| :--- | :--- | :--- |
| **1. Classificar mensagens por assunto** | Interpretação de linguagem | Textos livres e variados dos alunos precisam ser mapeados em categorias pré-definidas. |
| **2. Identificar a prioridade da solicitação** | Aplicação de regra + interpretação | Depende de critérios institucionais (ex.: prazo próximo, bloqueio de acesso, urgência financeira). |
| **3. Encaminhar a mensagem ao setor responsável** | Aplicação de regra | Uma vez definido o assunto/categoria, o roteamento segue tabela fixa de setores. |
| **4. Produzir um rascunho de resposta** | Geração de texto + consulta a informação | Exige redação clara, mas depende de dados atualizados da base acadêmica/financeira para não inventar informações. |
| **5. Enviar automaticamente respostas simples** | Decisão + geração de texto | Envolve risco operacional e de comunicação caso o modelo interprete mal a dúvida ou alucine prazos/regras. |
| **6. Apoiar decisões sobre revisão de nota, benefício financeiro ou medidas acadêmicas** | Decisão de alto impacto + aplicação de regra | Afeta diretamente direitos e vida acadêmica/financeira do estudante; envolve dados sensíveis e responsabilidade institucional. |

---

## 2. Análise Aprofundada de Funcionalidades Selecionadas (Nível Básico)

Foram selecionadas **4 funcionalidades** representativas para análise detalhada, cobrindo: tarefas candidatas a LLM, tarefas resolvíveis por mecanismos mais simples e tarefas envolvendo decisão de alto impacto.

### 2.1 Classificação de mensagens por assunto *(Aparentemente adequada a um LLM)*
- **Entrada:** Texto livre da mensagem enviada pelo estudante (e-mail, formulário ou chat).
- **Resultado esperado:** Atribuição de uma ou mais categorias padronizadas (ex.: `matrícula`, `documentos`, `pagamentos`, `calendário acadêmico`, `revisão de notas`, `acesso ao ambiente virtual`, `solicitações administrativas`).
- **Um LLM é adequado para essa tarefa?** Sim, como ferramenta de apoio à triagem, pois lida bem com linguagem informal, sinônimos e textos mal estruturados.
- **Que erros o modelo poderia cometer?** Classificar erroneamente mensagens ambíguas; escolher apenas uma categoria quando há múltiplos assuntos; inventar categorias fora da lista permitida.
- **Qual seria o impacto desses erros?** Encaminhamento para o setor errado, aumentando o tempo de espera do aluno e gerando retrabalho na equipe de atendimento.
- **Existe alternativa mais simples?** Sim: formulário estruturado com seleção obrigatória de assunto pelo próprio estudante no portal, ou regras por palavras-chave para casos óbvios.
- **Seria necessária revisão humana?** Recomendada para casos de baixa confiança ou mensagens com múltiplos assuntos/ambiguidade.

### 2.2 Produção de rascunho de resposta inicial *(Candidata parcial a LLM — requer cautela)*
- **Entrada:** Mensagem do estudante + contexto/categoria identificada.
- **Resultado esperado:** Texto cordial e estruturado sugerindo uma resposta inicial para o atendente revisar.
- **Um LLM é adequado para essa tarefa?** Parcialmente. É bom para estruturar o texto e manter o tom adequado, mas **não possui acesso nativo** às regras atualizadas da instituição nem à situação individual do aluno.
- **Que erros o modelo poderia cometer?** Alucinar datas do calendário, valores de taxas, prazos de revisão de nota ou prometer deferimentos que não existem.
- **Qual seria o impacto desses erros?** Desinformação oficial ao estudante, quebra de confiança e eventual passivo administrativo/jurídico se enviado sem checagem.
- **Existe alternativa mais simples?** Sim: biblioteca de respostas padrão (templates) associadas a cada categoria ou FAQ estruturado.
- **Seria necessária revisão humana?** **Obrigatória** antes de qualquer envio ao estudante.

### 2.3 Identificação de prioridade e encaminhamento ao setor responsável *(Resolvível de forma mais simples)*
- **Entrada:** Categoria do assunto, metadados da solicitação (ex.: curso, prazo, palavra-chave de bloqueio) e texto da mensagem.
- **Resultado esperado:** Nível de prioridade (`baixa`, `média`, `alta`) e fila de destino correta (Secretaria, Financeiro, Suporte TI, Coordenação).
- **Um LLM é adequado para essa tarefa?** Não é a melhor escolha como mecanismo principal. Regras de prioridade e roteamento organizacional devem ser determinísticas e auditáveis.
- **Que erros o modelo poderia cometer?** Variabilidade na definição de prioridade para casos idênticos (ex.: tratar um boleto vencido como "alta" hoje e "média" amanhã) ou encaminhar para setor inexistente.
- **Qual seria o impacto desses erros?** Atraso em demandas críticas (como aluno sem acesso a prova) e desorganização nas filas internas.
- **Existe alternativa mais simples?** **Sim.** Regras determinísticas (`SE assunto == pagamentos -> Financeiro`), formulários estruturados com triagem inicial e menus de autoatendimento.
- **Seria necessária revisão humana?** Apenas em exceções não previstas nas regras.

### 2.4 Apoio a decisões sobre revisão de nota, benefício financeiro ou medidas acadêmicas *(Decisão de alto impacto)*
- **Entrada:** Relato do estudante, argumentos, histórico acadêmico/financeiro e eventuais documentos comprobatórios.
- **Resultado esperado:** Deferimento, indeferimento ou parecer sobre nota, bolsa/desconto ou medida disciplinar/acadêmica.
- **Um LLM é adequado para essa tarefa?** **Não.** Modelos de linguagem geram texto provável, não realizam julgamento normativo, pedagógico ou jurídico confiável.
- **Que erros o modelo poderia cometer?** Viés no tratamento entre estudantes, aceitação indevida de argumentos manipulativos (*prompt injection* ou apelo emocional), invenção de critérios do regimento interno e incapacidade de justificar a decisão de forma auditável.
- **Qual seria o impacto desses erros?** Prejuízo direto a direitos estudantis, injustiça acadêmica/financeira, violação da LGPD (exposição de dados sensíveis) e responsabilização legal da instituição.
- **Existe alternativa mais simples?** Fluxo formal com formulário específico, checklists baseados no regimento interno e análise exclusiva por colegiado/setor competente.
- **Seria necessária revisão humana?** Mais do que revisão: a **decisão deve permanecer integralmente humana**.

---

## 3. Primeiro Prompt Protótipo e Testes Iniciais (Nível Básico)

Para validar na prática o comportamento de um LLM antes de avançar, foi criado o **Prompt v1** focado na funcionalidade **Classificação de mensagens por assunto** (ver detalhes completos e casos de teste em [`experimentos/prompt_v1_basico.md`](./experimentos/prompt_v1_basico.md)).

### Estrutura do Prompt v1
- **Contexto:** Atuação como assistente de triagem de uma instituição de ensino digital.
- **Tarefa:** Classificar a mensagem do estudante em uma das categorias institucionais permitidas.
- **Instruções:** Retornar apenas a categoria mais adequada e uma justificativa curta de 1 frase, sem inventar informações.
- **Formato esperado:** Bloco estruturado (`Categoria:` e `Justificativa:`).

### Registro dos Resultados Iniciais (3 Exemplos Fictícios)
Resultados obtidos com execução no Google Gemini (ver registro completo em [`experimentos/prompt_v1_basico.md`](./experimentos/prompt_v1_basico.md)):

| Caso | Mensagem Fictícia (Resumo) | Resultado Esperado | Resultado Obtido no Gemini | Observação (C05/C06/C09) |
| :--- | :--- | :--- | :--- | :--- |
| **Caso 1** | Dúvida direta sobre boleto com vencimento/desconto errado | `pagamentos` | `pagamentos` | Classificação correta e fiel ao texto. |
| **Caso 2** | Pedido de atestado de matrícula + erro de login no AVA | Múltiplos assuntos (`documentos` e `acesso ao ambiente virtual`) | `acesso ao ambiente virtual` (única categoria) | O prompt forçou escolha única; o modelo priorizou TI por inferência própria e deixou `documentos` fora da categoria. |
| **Caso 3** | Mensagem vaga ("aquele negócio no perfil" e medo de perder prazo) | Sinalização de ambiguidade / necessidade de esclarecimento | `solicitações administrativas` | Sem instrução de incerteza/recusa, o modelo "chutou" uma categoria genérica em vez de pedir revisão humana. |

### Síntese do Nível Básico
Os testes iniciais confirmam que a viabilidade de usar IA varia conforme a natureza e o risco da tarefa:
- Mesmo na tarefa mais promissora (classificação), um prompt simples apresenta limitações concretas diante de **múltiplos assuntos** e **ambiguidade**, exigindo iteração controlada e critérios claros no Nível Intermediário.
- Tarefas de **roteamento e prioridade** possuem alternativas determinísticas mais simples e previsíveis.
- Tarefas de **decisão de alto impacto** (revisão de nota, benefícios, medidas acadêmicas) não devem ser delegadas a um LLM.
