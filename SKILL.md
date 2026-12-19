---
name: gerar-licao-frances
description: Elaborar, ilustrar, diagramar e validar uma nova lição do curso pessoal de francês de Osvaldo L. Santos-Pereira, seguindo rigorosamente a estrutura, a tipografia e a metodologia da Leçon 01.
---

# Geração de aulas de francês

## 1. Finalidade e referência

O curso registra o aprendizado progressivo de francês de Oz, do nível A1 aos níveis mais avançados, com Dorothy como interlocutora. O material é destinado a falantes de português brasileiro. O documento é uma nota de estudo completa, com francês como língua principal e português como língua de tradução e explicação.

Antes de elaborar qualquer aula, leia [lesson01.tex](Leçon_01/lesson01.tex) e examine [lesson01.pdf](Leçon_01/lesson01.pdf). Esses arquivos são o modelo normativo de estrutura, paginação, estilo visual e macros. Consulte também as lições imediatamente anteriores para assegurar continuidade. Preserve os arquivos da primeira lição.

## 2. Entradas e progressão

Identifique o número consecutivo da aula, a data da sessão, o nível, o tema central e o conteúdo efetivamente praticado. Utilize o diálogo ou a transcrição disponibilizada pelo aluno quando houver. Se for necessário criar exemplos ou um diálogo didático complementar, trate-os como material fictício de estudo e não como transcrição literal de uma sessão real.

Planeje quatro categorias de vocabulário relacionadas ao tema, dez verbos, os fenômenos gramaticais e fonéticos pertinentes, os exercícios e uma personalidade francófona ainda não estudada. Reaproveite conceitos anteriores de forma cumulativa, introduzindo conteúdo novo de acordo com o nível. O presente do indicativo é o tempo prioritário no início do curso; a introdução de novos tempos e estruturas acompanha a progressão pedagógica.

## 3. Estrutura do PDF

A referência tem 11 páginas. Mantenha a sequência e a divisão abaixo como padrão. Cada seção começa em nova página, e cada bloco temático de vocabulário ocupa uma página. Adapte apenas a matéria da lição e, quando a complexidade do nível exigir, a extensão necessária para conservar a legibilidade. Não elimine seções para caber no número de páginas.

| Página de referência | Seção | Conteúdo |
|---|---|---|
| 1 | Couverture | Français, nível, número da lição, título francês e tradução, aluno, data, nível e resumos em francês e português. |
| 2 | Dialogue (Diálogo) | Diálogo contextualizado entre Oz e Dorothy, 14 falas na lição-modelo, cada uma seguida de tradução. |
| 3–6 | Vocabulaire (Vocabulário) | Quatro temas, cada um com nove entradas ilustradas em grade 3 × 3. |
| 7 | Grammaire (Gramática) | 14 exemplos na lição-modelo, com explicações breves em português. |
| 8 | Conjugaison (Conjugação) | Quadro de dez verbos e seis colunas de pronomes, seguido de dez exemplos bilíngues. |
| 9 | Prononciation (Pronúncia) | Tabela de três colunas, com 46 entradas na lição-modelo. |
| 10 | Exercices (Exercícios) | 16 atividades numeradas, com espaços para respostas. |
| 11 | Biographie (Biografia) | Retrato, dados da personalidade, biografia em francês, tradução integral e fontes. |

Os números da lição-modelo são a referência de densidade para aulas subsequentes. Mantenha quatro grades de nove termos, dez verbos e dezesseis exercícios no padrão habitual.

### Couverture

Reproduza a hierarquia do modelo: “Français A1” (atualizar o nível quando aplicável), “Leçon NN”, título em francês e tradução em itálico entre parênteses. Inclua “Aluno: Osvaldo L. Santos-Pereira”, a data real da sessão em português, nível e número da aula. Apresente o Résumé em francês e o Resumo em português, ambos em itálico, delimitados pela composição original. Não use cabeçalho ou rodapé na capa.

### Dialogue

Oz é um cientista excêntrico e bem-humorado, inclinado a grandes planos; Dorothy é sua interlocutora, que faz perguntas e conduz a conversa a situações concretas do cotidiano. O humor deve favorecer a memorização, com frases naturais e apropriadas ao nível do aluno.

Use as macros `\speaker` e `\explica` do modelo, com losango para Oz e ponto para Dorothy. Escreva primeiro a fala em francês; na linha seguinte, apresente sua tradução em português, recuada, em itálico e cinza. Destaque em negrito os verbos e o vocabulário-alvo. Use acentos, apóstrofos, elisões e pontuação francesa corretamente. Integre palavras e construções que serão retomadas nas demais seções.

### Vocabulaire

Escolha quatro temas coerentes com a sessão. Na primeira lição, os temas foram Les objets, Les lieux, Les couleurs e La nourriture; os temas novos devem refletir a matéria efetivamente estudada. Para cada categoria, crie nove ilustrações individuais, com enquadramento uniforme e representação inequívoca do significado, compondo uma grade 3 × 3.

Abaixo de cada imagem, escreva o termo francês em negrito, com seu artigo quando pertinente (un, une, le, la, l', les, du, de la, etc.), e a tradução portuguesa em itálico entre parênteses. O artigo deve ser linguisticamente correto e adequado ao significado. Utilize o mesmo estilo visual dentro da aula e entre aulas. Mantenha a linha final “Uso em contexto”, com exemplos coerentes com o conteúdo da página. As imagens não devem conter o texto das legendas incorporado.

### Grammaire

Apresente frases curtas em francês, em negrito, seguidas de explicações claras em português, em corpo menor e itálico. Retome a matéria do diálogo, tratando de artigos, gênero, número, concordância, elisão, preposições, negação e demais fenômenos pertinentes ao nível. Explique o funcionamento da construção e seu significado; evite terminologia que o aluno ainda não conhece sem defini-la. Utilize exemplos reais e idiomáticos.

### Conjugaison

Inclua uma breve introdução em português indicando o tempo e o modo verbal. Faça uma tabela com a coluna Verbe e os pronomes je, tu, il/elle, nous, vous e ils/elles. Os infinitivos ficam nas linhas; mostre todas as formas conjugadas, verificando irregularidades, acentos e ortografia. Após a tabela, use “Exemples du dialogue (Exemplos do diálogo)”, com uma frase francesa por verbo seguida da tradução portuguesa em itálico. Destaque a forma conjugada em negrito.

### Prononciation

Use uma tabela com as colunas Mot, API e Português e observação. Na abertura, explique que API (Alphabet phonétique international; em português, Alfabeto Fonético Internacional, AFI; em inglês, IPA) representa a pronúncia. Transcreva cada palavra ou expressão entre barras fonêmicas, com símbolos Unicode e a fonte DejaVu Sans definida no modelo. Inclua tradução e observação concisa sobre sons, vogais nasais, consoantes finais, r francês, vogais arredondadas, liaison ou outras dificuldades pertinentes. Confira as transcrições com fontes lexicográficas confiáveis; admita variantes legítimas quando relevantes e mantenha consistência com a variedade de francês adotada. A tabela deve ser legível e adequada à repetição oral.

### Exercices

Elabore dezesseis questões numeradas em ordem de dificuldade, reutilizando matéria do diálogo, das grades e das tabelas. Combine lacunas para conjugação, tradução do português para o francês, associação de termos, construção de frases e resposta em francês a perguntas contextualizadas. Instruções em português e enunciados franceses quando apropriado. Deixe espaço suficiente para resposta, usando linhas ou lacunas do modelo. A lição-modelo não possui gabarito; inclua-o somente se solicitado, mantendo-o separado da página de exercícios.

### Biographie

Selecione uma personalidade francófona, preferencialmente da ciência, matemática, filosofia, literatura ou história intelectual. O cabeçalho contém retrato à esquerda e nome, anos de nascimento e morte (ou nascimento, se viva), ocupação e descrição em francês e português à direita.

Inclua o bloco “Texte en français” (texto progressivo e acessível, no registro adequado ao nível) e “Tradução em português” (tradução completa, fiel, em itálico). A narrativa deve apresentar origem, trajetória, contribuições, contexto e legado, com fatos e datas conferidos. Reproduza as réguas horizontais do modelo e a linha final “Fontes”, usando links diretos para fontes acadêmicas, institucionais ou enciclopédicas confiáveis. Para retrato histórico autêntico, indique a origem e respeite os direitos de uso. Identifique explicitamente qualquer reconstrução ou retrato gerado como representação artística digital, sem apresentá-lo como documento histórico autêntico.

## 4. Tipografia e LaTeX

Reutilize o preâmbulo e as macros de Leçon_01/lesson01.tex. Preserve as dimensões e a identidade do modelo:

- Classe article, 10 pt, A5 (148 × 210 mm), orientação vertical, compilação LuaLaTeX.
- Fonte principal EB Garamond; fonte fonética DejaVu Sans por meio de fontspec e da macro `\ipafont`.
- Babel em português, com caracteres Unicode para francês e português.
- Margens: superior 17 mm, inferior 18 mm, esquerda e direita 15 mm. headheight 13 pt, headsep 7 mm, footskip 9 mm.
- Azul-marinho navy #09274A, muted #EEF2F6 e accent #A64E4E, definidos no preâmbulo original. Use fundo branco, textos escuros e traduções em cinza conforme o modelo.
- fancyhdr com réguas de 0,5 pt. Cabeçalho: seção à esquerda e data abreviada em francês à direita. Rodapé: lição e data à esquerda, número de página ao centro e nível (“Français A1”) à direita.
- Macro `\sectionpage` com quebra de página, título francês grande em negrito e azul-marinho à esquerda, tradução portuguesa em itálico e entre parênteses à direita.
- Parágrafos sem recuo, parskip 2 pt; manter a hierarquia de tamanhos e espaçamento da lição-modelo.
- Grade com três minipages de 0,313 da largura de texto, imagens de 23 mm de altura conforme a referência, linhas separadas por 3 mm. Prepare as imagens com proporções compatíveis e preserve sua razão de aspecto na inclusão.
- Tabelas com booktabs, array e tabularx, sem excesso de ornamentos. Use os tamanhos e espaçamentos do modelo como ponto de partida. Nenhum texto deve ultrapassar margens, sobrepor-se ou perder legibilidade.
- Links ativos em azul-marinho com hyperref.

Atualize consistentemente as ocorrências de número, data, nível e tema. Preserve a composição do documento e suas macros; não reutilize por engano a data ou o conteúdo de Leçon 01.

## 5. Estrutura dos arquivos

Cada aula é uma pasta autossuficiente, numerada consecutivamente:

```
Leçon_NN/
├── README.md
├── lessonNN.tex
├── lessonNN.pdf
└── images/
    ├── tema_1.jpg
    ├── ...
    ├── tema_9.jpg
    └── personalidade_illustration.png
```

Use nomes de temas em francês, minúsculos e estáveis, com numeração de 1 a 9 para cada conjunto; utilize JPG ou PNG para imagens, de acordo com a natureza do material. O README interno, em francês, segue Leçon_01/README.md: nível, autor, língua das explicações, breve apresentação, links para o PDF, o TeX e as imagens, instruções de compilação. Atualize a tabela de sessões no README da raiz, mantendo o perfil e os links do autor. Um único PDF reúne todo o conteúdo da sessão. Não inclua arquivos auxiliares do compilador (.aux, .log, .out etc.), cópias duplicadas ou imagens sem uso no PDF.

## 6. Compilação e controle de qualidade

A partir da pasta da aula, com as fontes instaladas, execute:

```bash
lualatex -interaction=nonstopmode -halt-on-error lessonNN.tex
lualatex -interaction=nonstopmode -halt-on-error lessonNN.tex
```

Substitua NN pelo número real da aula. Antes da entrega:

- Verifique que o número da aula, a data real da sessão e o nível estão corretos em capa, cabeçalho e rodapé.
- Revise francês, tradução, artigos, concordância, conjugação e transcrição fonética. Confira a biografia e os links das fontes.
- Confirme a ordem das seções, quatro grades com nove termos cada, dez verbos, dezesseis exercícios e biografia bilíngue.
- Confirme que todos os arquivos incluídos pelo LaTeX existem, que os caminhos são relativos, que o PDF compila sem erros e que não há glifos ausentes, caixas com conteúdo cortado ou texto fora das margens.
- Inspecione visualmente todas as páginas e compare a aparência com lesson01.pdf. Confira legibilidade, proporção das imagens, quebras de página, tabelas, acentos e símbolos fonéticos. Corrija e recompile quando necessário.
- Entregue o PDF compilado, seu fonte TeX e todas as imagens utilizadas. Quando o usuário solicitar uma revisão prévia, apresente os arquivos antes de publicar as alterações. Quando autorizar commit, registre na branch indicada, com mensagem descritiva, confira a publicação e informe o link do commit.
