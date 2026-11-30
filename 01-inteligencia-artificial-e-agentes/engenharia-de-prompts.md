# 🧠 Introdução à Engenharia de Prompts

**Curso:** Introdução à Engenharia de Prompts — DIO  
**Bootcamp:** Santander Cibersegurança do Zero à Prática

## 📝 Conteúdos estudados

- [x] Introdução.
- [x] Visão Geral da Engenharia de Prompts.
- [x] Aplicações Práticas da Engenharia de Prompts.
- [x] Leve seus Prompts ao Próximo Nível.

## 📈 Status

🟢 Curso concluído — 100%.

---

## 📖 Aulas 01 a 03 — Introdução

- Por que aprender Engenharia de Prompts?
- O que você precisa para começar?
- O que vamos explorar neste curso?

### 🎯 Objetivo

Conhecer a finalidade da Engenharia de Prompts e os assuntos que serão aprofundados no curso.

### 🧠 Conceitos introdutórios

Engenharia de Prompts é a prática de elaborar, testar e aprimorar instruções para modelos de IA. A introdução apresenta os temas de tokens, contexto, estrutura de prompts e utilização de ferramentas como o Copilot.

### 💡 O que aprendi

Compreendi que instruções claras e contextualizadas ajudam a obter respostas mais adequadas. Os conceitos de tokens e contexto serão aprofundados nas próximas aulas.

### 📌 Status

Três aulas introdutórias estudadas — anotações registradas.

---

## 📖 Aula 04 — Como os Modelos de Linguagem "Entendem" um Prompt?

### 🎯 Objetivo da aula

Compreender como os modelos de linguagem processam instruções por meio da tokenização e do mecanismo de atenção.

### 🧠 Mecanismo de atenção e contexto

Os modelos de linguagem utilizam mecanismos de atenção para identificar relações entre tokens e atribuir diferentes pesos às informações relevantes do contexto, em vez de interpretar cada palavra isoladamente.

Embora a atenção permita relacionar diferentes partes do texto, a geração da resposta geralmente ocorre token por token.

### 🔤 Tokenização

A tokenização divide o texto em unidades menores chamadas tokens, que podem representar palavras, partes de palavras ou sinais de pontuação.

Na aula, a professora demonstrou o Tokenizer da OpenAI. No exemplo exibido, um texto de 135 caracteres foi dividido em 24 tokens para o modelo selecionado. A quantidade de tokens pode variar conforme o tokenizador utilizado.

### 💻 Aplicação na revisão de textos

O contexto e as instruções do prompt ajudam o modelo a identificar quais aspectos de um texto devem ser revisados, permitindo respostas mais direcionadas à solicitação.

### 💡 O que aprendi

Compreendi que os LLMs utilizam mecanismos de atenção para relacionar informações do contexto e que a tokenização permite representar o texto em unidades processáveis. Aprendi que entender esses conceitos ajuda a elaborar instruções mais eficazes, inclusive para revisar textos.

### 📌 Status

Aula estudada — demonstração da professora registrada.

---

## 📖 Aula 05 — Como os Modelos de Linguagem "Lembram" do que foi Dito?

### 🎯 Objetivo da aula

Compreender como os modelos de linguagem utilizam a janela de contexto para manter a continuidade das conversas.

### 🧠 Janela de contexto (Context Window)

A janela de contexto representa o limite de tokens que um modelo consegue considerar em determinado processamento. As mensagens anteriores disponíveis nesse contexto permitem que o modelo produza respostas relacionadas ao que já foi discutido.

### 🔤 Limite de tokens

Quando o limite de contexto é atingido, informações antigas podem ser removidas para dar espaço às novas. Dependendo da aplicação, também podem ser resumidas ou selecionadas.

Como complemento técnico, a memória persistente oferecida por algumas aplicações é um recurso distinto da janela de contexto.

### 💡 O que aprendi

Compreendi que os modelos de linguagem não lembram das informações da mesma maneira que uma pessoa. Eles utilizam os tokens disponíveis na janela de contexto para manter a continuidade das respostas.

Aprendi que existe um limite para a quantidade de informações processadas e que detalhes anteriores podem deixar de estar disponíveis conforme a conversa cresce.

Por isso, fornecer novamente informações essenciais pode ajudar a manter a qualidade das respostas em conversas extensas.

### 📌 Status

Aula estudada — anotações registradas.

---

## 📖 Aula 06 — Elementos Essenciais de um Bom Prompt

### 🎯 Objetivo da aula

Compreender os principais elementos necessários para estruturar um prompt claro e direcionado.

### 📝 Elementos essenciais

| Elemento | Finalidade |
|---|---|
| Instrução inicial | Definir claramente a tarefa que o modelo deve realizar. |
| Contexto adequado | Fornecer informações relevantes para a interpretação da tarefa. |
| Exemplos | Orientar o modelo sobre o tipo de resultado esperado. |
| Dados de entrada | Disponibilizar informações que serão utilizadas na tarefa. |
| Formato de saída | Especificar a estrutura e a apresentação da resposta. |

### 💻 Demonstração da aula

A professora utilizou a criação de uma história para uma campanha de RPG de fantasia como exemplo de prompt estruturado, especificando o cenário, os personagens, exemplos narrativos e o formato esperado da história.

### 💡 O que aprendi

Compreendi que um bom prompt pode ser estruturado com uma instrução clara, contexto adequado, exemplos, dados de entrada e formato de saída.

Aprendi que esses elementos ajudam a reduzir ambiguidades e a obter respostas mais alinhadas ao objetivo da solicitação.

### 📌 Status

Aula estudada — anotações registradas.

---

## 📖 Aula 07 — Engenharia de Prompts no Dia a Dia

### 🎯 Objetivo da aula

Compreender como aplicar a Engenharia de Prompts em atividades pessoais e profissionais.

### 🛠️ Ferramenta apresentada

- Microsoft Copilot.

### 💻 Demonstração prática

A professora apresentou modelos de prompts para planejamento de metas pessoais e preparação para entrevistas de emprego.

No exemplo de desenvolvimento pessoal, o prompt considera objetivos, disponibilidade de tempo e orçamento, solicitando metas mensuráveis, recursos de aprendizagem, cronograma semanal, acompanhamento do progresso e estratégias para superar obstáculos.

Também foi apresentado um modelo de prompt para simular entrevistas de emprego considerando o perfil profissional e as características da vaga.

### 💡 O que aprendi

Compreendi que a Engenharia de Prompts pode ser aplicada em atividades do cotidiano, não apenas na programação. Fornecer contexto, objetivos, limitações e um formato de saída ajuda a obter sugestões mais adequadas às necessidades do usuário.

### 📌 Status

Aula estudada — demonstração da professora registrada.

---

## 📖 Aula 08 — Cuidados na Aplicação de Prompts

### 🎯 Objetivo da aula

Compreender os riscos das alucinações em modelos de linguagem e a importância de avaliar criticamente suas respostas.

### 🧠 Alucinações da Inteligência Artificial

Alucinações ocorrem quando um modelo gera informações incorretas ou inventadas, apresentando-as de maneira aparentemente convincente.

### 💻 Demonstração da aula

A professora apresentou uma pergunta ao Microsoft Copilot baseada em uma premissa fictícia: peixes que respiram fogo e seus possíveis impactos na flora submarina.

Na resposta exibida, a ferramenta reconheceu a situação como hipotética. O exemplo ajuda a compreender a importância de distinguir fatos de cenários imaginários.

### 💡 O que aprendi

Compreendi que os modelos de linguagem podem gerar informações incorretas e que suas respostas não devem ser aceitas automaticamente como verdadeiras.

### 🔐 Boas práticas e relação com a cibersegurança

Como complemento ao conteúdo estudado, é importante verificar informações em fontes confiáveis, avaliar as premissas dos prompts e validar resultados antes de utilizá-los em decisões técnicas ou análises de segurança.

### 📌 Status

Aula estudada — anotações registradas.

---

## 📖 Aula 09 — Considerações Finais e Próximos Passos

### 💡 O que aprendi

Compreendi que os fundamentos estudados são uma base para continuar aprimorando a comunicação com modelos de linguagem.

A professora recomendou aprofundar os estudos em duas áreas:

- Técnicas de Engenharia de Prompts.
- Parâmetros de inferência.

Esses assuntos representam próximos passos de aprendizagem, e não competências já dominadas.

### 📌 Status

Aula estudada — anotações registradas.

---

## 🏁 Conclusão do curso

Ao longo do curso, aprendi sobre tokenização, mecanismos de atenção, janela de contexto, estruturação de prompts, aplicações cotidianas e cuidados com alucinações. Compreendi a importância de formular instruções claras e avaliar criticamente as respostas da IA.

Pretendo aprofundar meus conhecimentos em técnicas de Engenharia de Prompts e parâmetros de inferência.

**Materiais de apoio:** concluídos, conforme registro de progresso na DIO.
