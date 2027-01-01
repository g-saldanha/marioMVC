# Mario Kart de tabuleiro

Jogo de tabuleiro em turnos para dois jogadores em rede, inspirado em Mario Kart. Feito em Java com Swing e arquitetura MVC, na UFSC, em 2019.

## Como funciona

- Cada jogador corre em uma faixa de 20 posições
- Em cada turno, o jogador movimenta ou ataca, e o dado define o valor
- Cada jogador começa com 100 de energia
- A pista tem ponto de controle e chegada

## Arquitetura

| Pasta | Papel |
|---|---|
| `src/modelo` | Regras: pista, posições, jogadores, dado e premiação |
| `src/visao` | Telas e botões em Swing |
| `src/controlador` | Liga as ações da tela às regras |
| `servidor`, `netgames` | Partida em rede com o NetGames, framework didático da UFSC |
| `modelagem` | Modelagem UML, no Visual Paradigm |

Os textos da interface ficam em uma única classe, `Constantes`, para facilitar a tradução.

## Como executar

Com o JDK 8:

```bash
mkdir -p out
find src -name '*.java' > fontes.txt
javac -encoding UTF-8 -cp "lib/*:netgames/*" -d out @fontes.txt
cp -r src/imagens out/ 2>/dev/null
java -cp "out:lib/*:netgames/*" modelo.Gerenciador
```

No Windows, troque `:` por `;` nos caminhos.

Para jogar em rede, inicie antes o servidor:

```bash
cd servidor && java -jar servidor.jar
```

Veja também o [guia do NetGames](https://www.inf.ufsc.br/~ricardo.silva/INE5417e5608/trabalho5.htm).

## Limitação conhecida

A escolha de personagem tem tela e regra, mas ainda não é aberta no início da partida. Os jogadores começam como Mario e Luigi.
