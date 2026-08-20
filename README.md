# Aula 3 — Cláusula SELECT com Junções (JOINs)

Site interativo em **HTML, CSS e JavaScript puros** para dar a aula de SQL sobre junções.
Abra o `index.html` no navegador (ou rode o servidor local) e vá acompanhando as seções junto com este roteiro.

> **Este README é o seu roteiro de aula.** Ele foi escrito de forma bem "mão na roda":
> tem exatamente **o que você fala**, **o que você pergunta** e **o que mostrar na tela**.
> Você não precisa ser especialista — é só seguir a ordem. As explicações estão em
> linguagem simples, com analogias do dia a dia. Onde tiver 🗣️ é fala sua; onde tiver
> ❓ é uma pergunta pra turma; onde tiver 💻 é o que mostrar no site.

---

## Como rodar o site

- **Jeito simples:** dê dois cliques no arquivo `index.html`.
- **Com servidor local (recomendado para projetar):**
  ```bash
  npm install
  npm run dev
  ```
  Depois abra o endereço que aparecer (porta 3000).

---

## Visão geral do tempo (150 minutos)

| Bloco | Tema | Tempo |
|------:|------|:-----:|
| 1 | Abertura e "por que isso importa" | 10 min |
| 2 | Por que separar dados em tabelas (PK e FK) | 20 min |
| 3 | As tabelas de exemplo | 10 min |
| 4 | INNER JOIN | 20 min |
| — | ☕ Intervalo | 10 min |
| 5 | LEFT JOIN e RIGHT JOIN | 25 min |
| 6 | FULL OUTER JOIN e CROSS JOIN | 15 min |
| 7 | SELF JOIN | 15 min |
| 8 | Playground ao vivo | 10 min |
| 9 | Quiz com a turma | 10 min |
| 10 | Fechamento | 5 min |

> Não precisa cronometrar. Se um bloco render mais, tire de outro. O importante é
> chegar no INNER e no LEFT com calma — são os dois que mais caem em prova e no trabalho.

---

## Bloco 1 — Abertura (10 min)

🗣️ *"Bom dia, pessoal! Hoje a nossa aula é sobre uma das coisas mais usadas no mundo real
de banco de dados: **juntar tabelas**. Sabe quando você abre um sistema — um e-commerce,
um app de banco, o sistema da faculdade — e a tela mostra o seu nome junto com os seus
pedidos, suas notas, seus dados? Quase nunca isso está tudo numa tabela só. Está espalhado.
E é o **JOIN** que junta essas partes na hora de mostrar pra gente. Então hoje a gente vai
aprender a fazer essa 'costura'."*

❓ *"Quem aqui já usou o comando `SELECT` pra buscar dados de UMA tabela?"*
(Deixe alguns responderem. A ideia é lembrar que eles já sabem o SELECT básico — hoje é o
próximo degrau.)

🗣️ *"Perfeito. O `SELECT` de uma tabela vocês já mandam bem. Hoje a gente vai pegar DUAS
tabelas e ensinar o banco a combiná-las. Vou mostrar tudo num site que preparei — bora."*

💻 Mostre a tela inicial (Hero) e leia o código de exemplo em voz alta, sem entrar em
detalhes ainda — é só pra plantar a curiosidade. Depois clique em **"Começar a aula ↓"**.

---

## Bloco 2 — Por que os dados ficam separados? (20 min)

💻 Vá até a seção **"Introdução"**.

🗣️ *"Imagina que a gente tem alunos e cursos. Se eu guardasse o nome do curso dentro do
cadastro de CADA aluno, o que ia acontecer se o curso mudasse de nome? Eu teria que sair
corrigindo em aluno por aluno. Um trabalhão, e cheio de risco de erro."*

❓ *"Se 500 alunos são do mesmo curso e o nome do curso muda, quantos lugares eu teria que
corrigir se estivesse repetido?"* (Resposta esperada: 500. É o gancho pra dizer: por isso
a gente NÃO repete.)

🗣️ *"Então a gente faz diferente: cria uma tabela só de cursos, e em cada aluno a gente
guarda só um número que 'aponta' pro curso. Muda o nome? Mudo num lugar só."*

Agora explique as duas chaves (estão nos três cards do site):

🗣️ *"Esse número que identifica cada linha de forma única a gente chama de **chave primária**,
a **PK**. Pensa nela como o RG da linha: não repete. E o número que fica no aluno, apontando
pro curso, é a **chave estrangeira**, a **FK** — é tipo um 'link' pra outra tabela."*

💻 Aponte para os cards **PK**, **FK** e **JOIN** enquanto fala.

🗣️ *"E o **JOIN**? É exatamente a operação que segue esse link e junta as duas linhas.
Ele compara a chave de uma tabela com a da outra e, quando bate, cola as duas lado a lado.
Guarda essa frase: **'quando bate, cola'**."*

❓ *"Na nossa turma, se cada aluno tem um 'número de matrícula' único, isso seria mais parecido
com uma chave primária ou estrangeira?"* (Resposta: primária — identifica o aluno.)

---

## Bloco 3 — As tabelas de exemplo (10 min)

💻 Vá até a seção **"Tabelas"** e mostre as tabelas `clientes` e `pedidos`.

🗣️ *"Pra tudo ficar concreto, a aula inteira vai usar essas duas tabelas. À esquerda,
`clientes`: Ana, Bruno, Carla e Diego. À direita, `pedidos`, ligados ao cliente pelo campo
`cliente_id`."*

🗣️ *"Reparem em dois detalhes de propósito, porque eles são o pulo do gato da aula:"*

1. 🗣️ *"**Carla e Diego não têm nenhum pedido.** São clientes que ainda não compraram nada."*
2. 🗣️ *"**O pedido 104 (a Webcam) tem `cliente_id = 9`**, e não existe cliente número 9.
   A gente chama isso de pedido **órfão** — ele aponta pra um cliente que não existe."*

❓ *"Se eu pedir pro banco 'me traga o nome do cliente de cada pedido', o que vocês acham que
vai acontecer com a Webcam, que não tem dono?"* (Deixe eles chutarem. Guarde a resposta —
vai fazer sentido no LEFT/RIGHT.)

🗣️ *"Segura esses dois casos na memória: **cliente sem pedido** e **pedido sem cliente**.
Cada tipo de JOIN trata esses dois de um jeito. É literalmente isso que diferencia um JOIN
do outro."*

---

## Bloco 4 — INNER JOIN (20 min)

💻 Vá até a seção **"INNER"**.

🗣️ *"O primeiro e mais usado é o **INNER JOIN**. Ele é o mais 'exigente': só traz as linhas
em que a ligação bate dos DOIS lados. Se faltar par de qualquer lado, a linha não aparece."*

💻 Mostre o código na tela e leia devagar:

```sql
SELECT c.nome, p.produto
FROM clientes c
INNER JOIN pedidos p ON c.id = p.cliente_id;
```

🗣️ *"Vamos ler isso em português: 'pega o nome do cliente e o produto, das tabelas clientes
e pedidos, juntando onde o id do cliente é igual ao cliente_id do pedido'. Aquele `c` e `p`
são só apelidos pras tabelas, pra eu não ter que escrever o nome inteiro toda hora."*

💻 Mostre o **Resultado** logo abaixo.

🗣️ *"Olha o resultado: só aparecem Ana, Ana e Bruno — porque só eles têm pedido. Sumiram a
Carla e o Diego (não compraram) E sumiu a Webcam órfã (não tem dono). O INNER descarta tudo
que não tem par."*

❓ *"Por que a Ana aparece DUAS vezes no resultado?"* (Resposta: ela tem dois pedidos —
Teclado e Mouse. Cada par vira uma linha.)

🗣️ *"Resumo do INNER: **é a interseção**, só o que existe nos dois lados. Se você quer
'clientes QUE compraram', o INNER é o cara."*

---

## ☕ Intervalo (10 min)

🗣️ *"Vamos fazer 10 minutinhos de pausa. Quando voltar, a parte mais importante: como trazer
também quem NÃO tem par."*

---

## Bloco 5 — LEFT JOIN e RIGHT JOIN (25 min)

💻 Vá até a seção **"LEFT / RIGHT"**.

🗣️ *"Agora imagina que o gerente pede: 'quero a lista de TODOS os clientes, e ao lado o que
cada um comprou — inclusive quem não comprou nada'. Com INNER isso é impossível, porque ele
apaga quem não tem par. Pra isso existe o **LEFT JOIN**."*

💻 Mostre o código e o resultado do LEFT (lado esquerdo da tela).

🗣️ *"O LEFT JOIN diz: 'mantenha TODAS as linhas da tabela da esquerda, mesmo sem par'.
Como clientes está à esquerda, todo mundo aparece. E quando não tem pedido? O banco preenche
com **NULL**, que quer dizer 'vazio / não existe valor aqui'. Olha a Carla e o Diego: aparecem
com NULL no produto."*

❓ *"Qual seria a consulta perfeita pra achar 'clientes que NUNCA compraram'?"*
(Conduza: é um LEFT JOIN e depois filtrar onde o produto ficou NULL. Não precisa escrever
agora, só plantar a ideia.)

🗣️ *"Agora o **RIGHT JOIN** é o espelho: ele preserva a tabela da DIREITA. Olha o resultado
do lado direito da tela — agora a Webcam órfã aparece, com o nome do cliente em NULL, porque
o pedido existe mas o dono não."*

💻 Aponte para a caixa de dica (callout).

🗣️ *"Detalhe importante pro dia a dia: quase todo RIGHT pode virar um LEFT só trocando a
ordem das tabelas. Por isso, no mundo real, a galera usa LEFT quase o tempo todo e o RIGHT
é raro. Não se assustem se virem só LEFT por aí."*

❓ *"'Todos os clientes com ou sem pedido' → LEFT ou RIGHT? E 'todos os pedidos, mesmo os
órfãos' → qual?"* (Respostas: LEFT preservando clientes; RIGHT preservando pedidos —
ou LEFT com as tabelas invertidas.)

---

## Bloco 6 — FULL OUTER JOIN e CROSS JOIN (15 min)

💻 Vá até a seção **"FULL / CROSS"**.

🗣️ *"O **FULL OUTER JOIN** é o 'traz tudo': mantém as sobras dos DOIS lados ao mesmo tempo.
Clientes sem pedido aparecem (com NULL no produto) E pedidos órfãos aparecem (com NULL no
nome). É a união completa."*

❓ *"Se o INNER é a interseção, o FULL seria mais parecido com o quê?"* (Resposta: a união —
tudo dos dois lados.)

🗣️ *"Já o **CROSS JOIN** é o mais 'doido': ele combina CADA linha da esquerda com CADA linha
da direita. Não tem `ON`. Com 4 clientes e 4 pedidos, dá 4 × 4 = 16 linhas."*

💻 Mostre a caixa de aviso (callout laranja).

🗣️ *"E aqui vai o alerta de segurança da aula: se você esquecer o `ON` num JOIN, o banco
pode acabar fazendo um CROSS sem querer. Com tabelas grandes, isso vira MILHÕES de linhas e
pode travar o sistema. Então: **JOIN sem `ON`, acende o alerta na cabeça**."*

---

## Bloco 7 — SELF JOIN (15 min)

💻 Vá até a seção **"SELF"**.

🗣️ *"Tem um caso que confunde muita gente e é super elegante: o **SELF JOIN**, quando a
tabela se junta com ela mesma. Parece estranho, mas é comum."*

🗣️ *"Olha a tabela `funcionarios`: cada um tem um `gerente_id`, e o gerente também é um
funcionário — está na MESMA tabela. Como eu mostro 'fulano → nome do chefe dele' se os dois
estão na mesma tabela?"*

💻 Mostre o código do SELF JOIN.

🗣️ *"O truque é dar dois apelidos diferentes pra mesma tabela: `f` pro funcionário e `g` pro
gerente. Aí eu ligo `f.gerente_id = g.id`. É como se eu tivesse duas cópias da tabela lado
a lado. A Sofia tem gerente NULL porque ela é a chefona — não tem chefe acima."*

❓ *"Se eu quisesse listar 'quem é chefe de quem' numa rede social (tipo 'quem segue quem'),
daria pra usar a mesma ideia?"* (Resposta: sim! É o mesmo padrão — tabela ligada a ela mesma.)

---

## Bloco 8 — Playground ao vivo (10 min)

💻 Vá até a seção **"Playground"**.

🗣️ *"Agora vamos brincar. Aqui eu escolho o tipo de junção e clico em Executar, e o site
calcula o resultado na hora, com aquelas mesmas tabelas."*

Faça esta sequência **na frente da turma**, pedindo pra eles preverem antes de clicar:

1. 💻 Escolha **INNER** → ❓ *"Quantas linhas vão sair?"* → Execute (saem 3).
2. 💻 Escolha **LEFT** → ❓ *"E agora, quem vai aparecer a mais?"* → Execute (Carla e Diego com NULL).
3. 💻 Escolha **RIGHT** → ❓ *"Quem entra agora que não estava no LEFT?"* → Execute (a Webcam órfã).
4. 💻 Escolha **FULL** → ❓ *"Junta as duas sobras?"* → Execute.
5. 💻 Escolha **CROSS** → ❓ *"Aposto que ninguém acerta o número..."* → Execute (16!).

🗣️ *"Viram como muda? A tabela é a MESMA — o que muda é só o tipo de JOIN, e o resultado é
totalmente diferente. É por isso que escolher o JOIN certo importa tanto."*

---

## Bloco 9 — Quiz com a turma (10 min)

💻 Vá até a seção **"Quiz"**.

🗣️ *"Pra fechar, um quiz rapidinho. Vou ler cada pergunta, vocês respondem, e o site já mostra
se acertou e o porquê. Não vale só chutar na alternativa mais comprida — dessa vez elas têm
tamanho parecido de propósito! 😄"*

Como conduzir:

- Leia a pergunta em voz alta (e o código, quando tiver).
- ❓ Peça pra turma votar (mão levantada ou responder junto) **antes** de você clicar.
- Clique na alternativa que a maioria escolheu e leia a explicação que aparece.
- Use os erros como oportunidade: se erraram, volte rapidinho na seção correspondente.

> **Gabarito rápido pra você (as alternativas embaralham a cada vez, então guie pelo texto):**
> 1. INNER JOIN · 2. Cláusula ON · 3. 5 linhas · 4. CROSS JOIN · 5. Valor NULL ·
> 6. Inverter a ordem das tabelas · 7. O apelido g é o chefe · 8. FULL OUTER JOIN ·
> 9. Descartar linhas sem par · 10. 16 linhas.

---

## Bloco 10 — Fechamento (5 min)

🗣️ *"Recapitulando em uma frase cada:"*

- 🗣️ *"**INNER** = só o que casa dos dois lados (a interseção)."*
- 🗣️ *"**LEFT** = tudo da esquerda, faltou par vira NULL."*
- 🗣️ *"**RIGHT** = tudo da direita (o espelho do LEFT)."*
- 🗣️ *"**FULL** = tudo dos dois lados (a união)."*
- 🗣️ *"**CROSS** = todas as combinações (cuidado!)."*
- 🗣️ *"**SELF** = a tabela junto com ela mesma, usando apelidos."*

🗣️ *"E a frase mágica da aula, que resolve 90% dos casos: **'quando bate, cola'**. O JOIN
compara as chaves e, quando batem, cola as linhas. O tipo de JOIN só decide o que fazer com
quem NÃO bateu."*

❓ *"Alguém me dá um exemplo de uma tela de app onde, com certeza, tem um JOIN por trás?"*
(Ex.: seu perfil + suas postagens, seu carrinho + os produtos, suas notas + as matérias.)

🗣️ *"É isso, pessoal! Na próxima a gente pratica escrevendo as consultas. Valeu!"*

---

## Colinha de emergência (se travar em alguma pergunta)

- **NULL** não é zero nem vazio — é "não existe valor aqui". Aparece quando um JOIN não achou par.
- **ON** é onde vai a ligação entre as tabelas (`ON a.x = b.y`). **WHERE** filtra depois.
- **Apelido (alias)** é só um apelido curto pra tabela (`clientes c`) pra escrever menos.
- **INNER** tira quem não tem par; os **OUTER** (LEFT/RIGHT/FULL) mantêm quem não tem par com NULL.
- Se alguém perguntar "qual usar?": comece pensando "eu quero manter quem não tem par?".
  Se **não** → INNER. Se **sim, de um lado** → LEFT. Se **sim, dos dois** → FULL.

---

## Estrutura dos arquivos

```
.
├── index.html    → conteúdo e seções da aula
├── styles.css    → visual (tema "terminal SQL")
├── script.js     → playground de JOINs + quiz
└── README.md     → este roteiro de aula
```
