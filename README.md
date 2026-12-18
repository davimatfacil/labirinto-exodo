# Labirinto do Êxodo

Jogo de labirinto para a EBD. A criança guia o povo de Israel 👪 pelo deserto, numa grade vista de cima, e passa por quatro paradas de Êxodo 13 a 17. A lição que amarra tudo: **Deus cuida um dia de cada vez**. Tudo está em um único arquivo, `index.html`, com HTML, CSS e JavaScript puros, desenhado num `<canvas>`. Não usa biblioteca nem imagem, então funciona no GitHub Pages ou abrindo o arquivo direto no navegador.

O labirinto muda a cada partida (é sorteado), então a turma pode jogar várias vezes sem decorar o caminho.

## As duas abas

As duas abas usam **o mesmo motor**. O que muda é só o tamanho do labirinto e algumas regras.

| Fase | 🐑 Pequenos | 🧭 8 a 12 anos |
|---|---|---|
| 1. A coluna de nuvem e de fogo | Labirinto pequeno (20 salas). A nuvem ☁️ **espera** a criança. À noite ela vira fogo 🔥 e o mapa fica só um pouco mais escuro. | Labirinto grande (54 salas). A nuvem **não espera**: quem fica a mais de 3 passos dela se perde. À noite só o fogo ilumina o mapa. |
| 2. As águas amargas de Mara | Achar o pedaço de madeira e levar até a água amarga. | O mesmo, mas a água dos odres 💧 acaba: cada passo gasta um pouco. |
| 3. O maná do céu | Um dia: pegar 3 maná e voltar para a tenda. | Quatro dias (1, 2, 6 e 7). A sobra guardada no jarro estraga; no sexto dia pega o dobro; no sétimo descansa. |
| 4. A água da rocha | Levar Moisés até a rocha. | Antes, pegar o bordão e chamar 3 anciãos 👴. |

Nos pequenos ninguém perde estrela: o jogo só mostra o caminho e dá dicas. Nos maiores, cada fase dá `3 − erros` estrelas, com mínimo de 1. O máximo é 12.

| O que conta como erro (só 8 a 12 anos) | Fase |
|---|---|
| Afastar-se mais de 3 passos da nuvem (o povo se perde e volta para trás dela) | 1 |
| Deixar a água dos odres acabar (a fase recomeça no mesmo labirinto) | 2 |
| Guardar maná no jarro em dia que não é o sexto (estraga na manhã seguinte) | 3 |

## O texto bíblico

Os versículos que aparecem no jogo são da **NAA** e foram conferidos em duas fontes (bible.com e bibliaonline.com.br):

| Onde aparece | Texto |
|---|---|
| Fase 1 | Êxodo 13:21 |
| Fase 2 | Êxodo 15:22 (três dias sem água), 15:24 (o povo murmurou, quando a água acaba) e 15:25 (a madeira e as águas doces) |
| Fase 3 | Êxodo 16:4 (o pão do céu), 16:5 (o dobro no sexto dia), 16:20 (bichos e mau cheiro), 16:26 (no sábado não há nada a recolher) |
| Fase 4 | Êxodo 17:1 (sem água em Refidim) e 17:6 (bata na rocha) |
| Final | Mateus 6:11 (o pão nosso de cada dia) |

**Simplificações feitas para as crianças.** É bom o professor saber delas:
- **Fase 1.** O texto diz que o Senhor ia adiante do povo de dia e de noite. A regra "fique a no máximo 3 passos da nuvem" e o fato de a noite chegar no meio do caminho são escolhas do jogo para mostrar essa ideia.
- **Fase 2.** No texto, o Senhor **mostrou** a madeira a Moisés (v. 25). No jogo a criança procura a madeira. A água que acaba nos odres é uma invenção do jogo, inspirada nos três dias sem água do v. 22.
- **Fase 3.** O texto fala de uma medida por pessoa (v. 16); o jogo usa "3 porções por dia" para a família. Os dias 3, 4 e 5 são pulados com um cartão. No texto, Moisés manda ninguém guardar (v. 19); no jogo, pegar a mais é uma **escolha** da criança com o botão 🏺, para ela decidir e ver o resultado (v. 20). O maná guardado no sexto dia não estraga, como nos v. 23 e 24.
- **Fase 4.** O texto diz "alguns dos anciãos" (v. 5); o número 3 é do jogo. A água correndo pelo caminho é só um desenho. O nome do lugar, Massá e Meribá (v. 7), não aparece no jogo.

---

## Como o código foi feito

O script, no fim do `index.html`, está dividido em 10 blocos numerados nos comentários. Abaixo vai a ideia de cada um, com as contas.

### 1. Os dados: as abas mudam só números

Os textos das fases ficam no objeto `TEXTOS` e as regras de cada aba ficam em `ABAS`:

```js
pequenos: { coluna:{cw:5, ch:4, espera:true,  penaliza:false, escuro:false, passoMs:450}, ... },
maiores:  { coluna:{cw:9, ch:6, espera:false, penaliza:true,  escuro:true,  passoMs:800}, ... }
```

O código das fases só lê esses campos. Por isso foi barato fazer a segunda aba: é a mesma função com outros números. Para criar uma terceira aba (por exemplo, para adolescentes) basta copiar um bloco de `ABAS` e mudar os valores.

### 2. Sorteio com semente (mulberry32)

`Math.random()` dá números diferentes a cada vez e não deixa repetir um labirinto. O `mulberry32(semente)` é uma pequena fórmula que, a partir de um número inicial (a semente), gera uma sequência que **parece** aleatória entre 0 e 1, mas é sempre a mesma para a mesma semente. Isso permite:
- recomeçar a fase de Mara **no mesmo labirinto** quando a água acaba;
- testar o jogo com sementes fixas.

Para escolher um item de uma lista com `n` opções usamos `Math.floor(rnd() * n)`. Exemplo: se `rnd()` deu 0,62 e há 3 vizinhos, ⌊0,62 × 3⌋ = ⌊1,86⌋ = 1, então escolhe o segundo vizinho (as posições começam em 0).

### 3. O labirinto (busca em profundidade com pilha)

Um labirinto de `cw × ch` **salas** vira uma grade de quadradinhos com

$$W = 2\cdot cw + 1, \qquad H = 2\cdot ch + 1.$$

As salas ficam nas posições ímpares; entre duas salas vizinhas há um quadradinho que pode ser parede (duna) ou passagem. Nos pequenos: 5 × 4 = 20 salas numa grade de 11 × 9 = 99 quadradinhos.

O algoritmo é como explorar uma caverna com um novelo de lã:
1. Começa na sala do canto e marca como visitada.
2. Sorteia uma vizinha ainda não visitada, derruba a parede entre as duas e vai para lá (empilha).
3. Se não há vizinha nova (beco), volta um passo (desempilha).
4. Termina quando a pilha esvazia: todas as salas foram visitadas.

**A matemática que garante que sempre existe saída.** Cada sala nova é aberta por **exatamente uma** passagem, e a primeira sala não precisa de nenhuma. Então, com N salas, há N − 1 passagens. Um conjunto de N pontos ligados por N − 1 ligações, sem ninguém isolado, é uma **árvore** (em teoria dos grafos): entre quaisquer duas salas existe **um único caminho**. Nos pequenos são 20 salas e 19 passagens; nos maiores, 54 salas e 53 passagens. O teste confere essas contas em 150 labirintos.

Esse "caminho único" é o que dá sentido à fase da nuvem: quem entra num corredor que não é o da nuvem chega a um beco sem saída e precisa voltar.

### 4. Distâncias: busca em largura (BFS)

Para saber quantos passos separam duas casas, o jogo faz uma busca em largura, que funciona como uma pedra jogada na água: a casa de partida recebe 0, as vizinhas recebem 1, as vizinhas delas recebem 2, e assim por diante. Exemplo numa grade pequena (`#` é duna):

```
S . .        0 1 2
# # .   →    # # 3
. . .        6 5 4
```

A casa de baixo à esquerda está a 6 passos de S, embora pareça perto, porque é preciso dar a volta. Guardando de onde cada casa foi alcançada (o `pai`), dá para refazer o caminho de trás para a frente. O jogo usa a BFS para:
- traçar a rota da nuvem até a tenda;
- pôr a água de Mara e a rocha na sala **mais longe** da partida;
- achar os **becos sem saída** (salas com uma saída só) fora do caminho principal, onde ficam a madeira, o bordão e os anciãos;
- pôr a tenda do maná num beco, para ninguém passar por ela sem querer;
- pôr o maná primeiro nos becos, para a criança nunca ser obrigada a pisar num maná que não quer. Um beco nunca fica no meio do caminho entre outras duas salas, justamente porque tem uma saída só.

### 5. Sons sem arquivos

Os sons são criados na hora com a Web Audio API: um oscilador toca uma nota com volume que sobe e desce rápido. O som de acerto é uma sequência de notas (por exemplo 523, 659 e 784 Hz, que são Dó, Mi e Sol). O botão 🔊 desliga, e a escolha fica salva no navegador.

### 6. Estado e regras de cada fase

Tudo o que muda durante o jogo fica no objeto `est` (posição do povo, objetos no mapa, erros, dia do maná, água etc.). Cada toque numa seta chama `mover(dir)`, que confere se a casa é chão, se tem algo que bloqueia (a água de Mara, a rocha, a própria nuvem) e depois roda a regra da fase (`REGRAS`).

**A nuvem.** A rota até a tenda é uma lista de casas; a nuvem está na casa de número `k`. A cada `passoMs` milissegundos ela tenta andar uma casa:
- nos pequenos (`espera: true`), só anda se o povo estiver a 1 passo dela;
- nos maiores, anda sempre. Se a distância (pela BFS) passar de 3, o povo se perde e volta para trás da nuvem.

O povo não pode entrar na casa da nuvem, então nunca passa na frente dela. A noite começa quando `k` chega na metade da rota: com uma rota de 57 casas (a média nos maiores), a última posição é 56 e a noite começa em k = ⌊56 / 2⌋ = 28. A 0,8 segundo por casa, a fase leva cerca de 57 × 0,8 ≈ 46 segundos.

**Mara.** Nos maiores, a água dos odres é

$$\text{água} = \lceil 1{,}5 \times \text{ótimo} \rceil + 6,$$

onde "ótimo" é o menor número de passos da partida até a madeira e da madeira até a água. Exemplo: se o ótimo é 30, a água é ⌈45⌉ + 6 = 51 passos. Isso deixa uma folga de 21 passos para explorar um ou dois becos errados, mas não para andar à toa.

**O maná.** No fim de cada dia, a sobra vai para o jarro:

$$\text{sobra} = \text{coletado} - \min(\text{coletado}, 3).$$

| Dia | Precisa | Exemplo coletado | Sobra no jarro | Na manhã seguinte |
|---|---|---|---|---|
| 1 | 3 | 5 | 2 | estraga, perde estrela (16:20) |
| 2 | 3 | 3 | 0 | nada |
| 6 | 6 (o dobro) | 6 | 3 | não estraga: é para o sábado |
| 7 | 0 | 0 | 0 | descanso |

Depois de pegar o que precisa, pisar em outro maná não pega sozinho: aparece o botão "🏺 Guardar no jarro". Assim, guardar é uma decisão da criança.

**A rocha.** Ao tocar na rocha, o jogo confere o bordão e os anciãos. Se faltar algo, avisa o quê. Se estiver tudo certo, a água "corre" pela rota de volta, uma casa a cada 70 milissegundos.

### 7. Desenho no canvas

Cada casa da grade é um quadrado de 40 pixels. A grade dos maiores (19 × 13) vira uma imagem de 760 × 520. Para caber na tela, o jogo calcula uma escala

$$k = \min\left(\frac{\text{largura disponível}}{760},\ \frac{\text{altura disponível}}{520},\ 1{,}6\right).$$

Exemplo: num celular com 600 px de largura e bastante altura, k = 600 / 760 ≈ 0,79, e o mapa fica com 600 × 410 px. Em telas de alta densidade o canvas é desenhado com o dobro de pixels (`devicePixelRatio`) para não ficar borrado.

**A escuridão da noite (só nos maiores).** Para cada casa, o jogo mede a distância em linha reta até o fogo (`dc`) e até o povo (`dp`) e calcula quanta luz ela recebe:

$$\text{luz} = \max\left(1 - \frac{dc - 2{,}5}{1{,}5},\ 1 - (dp - 1)\right), \qquad \text{escuro} = 0{,}93\,(1 - \text{luz}),$$

com a luz limitada entre 0 e 1. Exemplos: a 2 casas do fogo, luz = 1 e a casa fica clara; a 3 casas, luz = 1 − 0,5/1,5 ≈ 0,67 e o escuro é 0,93 × 0,33 ≈ 0,31; a 4 casas, luz = 0 e o escuro é 0,93, quase preto. É o "para os iluminar" do v. 21.

### 8. Textos na tela

A barra de cima mostra as 4 fases (a atual com borda, as feitas em verde) e o objetivo do momento, por exemplo "maná 2 de 3" ou "Água nos odres: 23". A caixa de avisos ao lado das setas explica o que acabou de acontecer.

### 9. Cartões

Cada fase começa com um cartão: título, lugar, versículo e "Como jogar". O jogo fica parado enquanto o cartão está aberto, então o professor pode ler com a turma. Há cartões também para a troca de dia do maná, para quando a água acaba e para o final, que mostra as estrelas e Mateus 6:11.

Quando uma fase termina, o jogo espera um pouquinho antes de abrir o cartão (para a criança ver a água ficar doce, por exemplo). A função `depois()` guarda uma "senha" da fase; se nesse meio-tempo alguém trocar de aba, a senha muda e o cartão antigo não aparece no jogo novo.

### 10. Controles

- **Teclado:** setas ou W, A, S, D. Espaço ou Enter aciona o botão de ação (guardar no jarro, descansar).
- **Setas na tela:** botões de 76 px, bons para o dedo. Segurando, o povo continua andando a cada 230 ms.
- **Deslizar no mapa:** um arrasto de mais de 25 px anda uma casa na direção mais forte (horizontal ou vertical).

---

## Como foi testado

- **Teste automático com jsdom** (um navegador simulado em Node): 297 checagens OK. Ele confere os labirintos (150 sementes), joga as duas abas do começo à tela final (3 partidas nos pequenos, 2 nos maiores) e força os erros: ficar parado longe da nuvem, gastar a água de Mara, guardar maná a mais no dia 1, tocar na rocha sem o bordão. Confere também os versículos nos cartões e as estrelas (pequenos 12 de 12; maiores 9 de 12 com 3 erros forçados).
- **Varredura de 600 labirintos** (300 por aba): todas as fases montam sem faltar madeira, maná, bordão ou anciãos. A rota da nuvem tem de 15 a 39 casas nos pequenos e de 27 a 95 nos maiores.
- **Imagens do mapa** geradas fora do navegador para conferir o desenho: nuvem de dia, fogo à noite com a escuridão, Mara, maná e a água saindo da rocha.

**O que não foi testado:** não havia navegador real neste ambiente. Então não foram conferidos o som, o toque e o deslizar no celular, o tamanho dos botões na tela real, a fonte do Google e a aparência dos emojis no computador do projetor. Vale jogar uma vez no celular e uma vez no projetor antes da aula.

## Como publicar no GitHub Pages

1. Crie um repositório público (por exemplo `labirinto-exodo`) e envie `index.html` e `README.md`.
2. Em **Settings > Pages**, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`.
3. Em um ou dois minutos o jogo fica em `https://SEU-USUARIO.github.io/labirinto-exodo/`.

Este jogo está no ar em https://davimatfacil.github.io/labirinto-exodo/
