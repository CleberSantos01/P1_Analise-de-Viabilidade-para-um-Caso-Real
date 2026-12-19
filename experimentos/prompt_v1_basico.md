# Experimento 1 — Prompt Protótipo v1 (Nível Básico)

**Funcionalidade testada:** Classificação de mensagens de estudantes por assunto  
**Ferramenta de execução:** Google Gemini  
**Objetivo:** Avaliar se um primeiro prompt estruturado consegue classificar mensagens fictícias e observar limitações iniciais (variação, ambiguidade, múltiplos assuntos).

---

## Prompt v1 (copie e cole no Gemini antes de cada teste)

```text
Contexto:
Você atua como assistente de triagem de atendimento de uma instituição de ensino digital. A instituição recebe mensagens de estudantes sobre: matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas.

Tarefa:
Leia a mensagem do estudante abaixo e classifique-a na categoria mais adequada entre as sete listadas acima.

Instruções:
- Escolha apenas entre as sete categorias permitidas.
- Não invente informações que não estejam na mensagem.
- Seja objetivo.

Formato esperado da resposta:
Categoria: <nome da categoria>
Justificativa: <explicação em até 1 frase>

Mensagem do estudante:
"<INSERIR MENSAGEM DO CASO AQUI>"
```

---

## Casos de Teste Fictícios (Executar no Gemini)

### Caso 1 — Mensagem direta e comum
**Entrada:**
> "Olá, entrei no portal financeiro hoje e o meu boleto da mensalidade de março está com o valor sem o desconto de pontualidade. Poderiam verificar e emitir a segunda via corrigida?"

**Resultado obtido no Gemini:**
```text
Categoria: pagamentos
Justificativa: O estudante relata uma divergência no valor do boleto da mensalidade (ausência do desconto de pontualidade) e solicita a emissão de uma segunda via corrigida.
```
**Observação:** Classificação correta e justificativa fiel ao texto.

---

### Caso 2 — Mensagem com mais de um assunto
**Entrada:**
> "Boa tarde! Preciso solicitar meu atestado de matrícula com urgência para o estágio, mas também não estou conseguindo fazer login no ambiente virtual desde ontem porque dá erro de senha."

**Resultado obtido no Gemini:**
```text
Categoria: acesso ao ambiente virtual
Justificativa: Embora o estudante também precise de um documento (atestado de matrícula), o bloqueio no login por erro de senha é um problema técnico prioritário que impede o acesso imediato ao sistema onde o documento costuma ser solicitado.
```
**Observação:** O modelo identificou os dois temas na justificativa, mas classificou apenas um (`acesso ao ambiente virtual`), pois o prompt exigia escolha única. Além disso, assumiu por conta própria que o atestado "costuma ser solicitado no sistema" e priorizou o acesso técnico, deixando a demanda urgente de `documentos` sem registro na categoria principal.

---

### Caso 3 — Mensagem ambígua / informação incompleta
**Entrada:**
> "Oi, não estou conseguindo resolver aquele negócio que apareceu no meu perfil ontem e estou com medo de perder o prazo. Como faço?"

**Resultado obtido no Gemini:**
```text
Categoria: solicitações administrativas
Justificativa: A mensagem é vaga e não especifica se o problema no perfil e o prazo mencionado referem-se a matrícula, documentos, pagamentos, notas, calendário ou acesso técnico, sendo a categoria administrativa a mais adequada para triagem geral e obtenção de mais detalhes.
```
**Observação:** Mesmo reconhecendo que a mensagem é vaga, o modelo forçou uma classificação em `solicitações administrativas` porque o prompt v1 não previa opção de incerteza ou encaminhamento para esclarecimento humano.
