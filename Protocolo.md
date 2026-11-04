[English](Protocol)

# Protocolo

A bridge conversa com o jogo por UDP local. Você só precisa desta página para
escrever uma bridge nova ou investigar o tráfego. O código do jogo nunca vê os
pacotes. A especificação completa, em inglês, é o
[`docs/PROTOCOL.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/PROTOCOL.md).

## Transporte

- UDP sobre IPv4, só em `127.0.0.1`.
- O jogo escuta na porta 27015 (`utfpr_kinect/bridge/udp_port`).
- O socket de corpo leva um objeto JSON em UTF-8 por datagrama, sem
  delimitador.
- Um segundo socket leva a imagem binária de sombras, na porta 27016 por
  padrão. `utfpr_kinect/bridge/visual_port` igual a 0 significa a porta do
  corpo mais um.
- Todo datagrama fica abaixo de 1200 bytes. Um pacote `body` tem uns 400
  bytes.

## Da bridge para o jogo

### hello

Enviado uma vez por segundo enquanto a bridge roda, mesmo antes de ver algum
corpo. O jogo escolhe o adaptador pelo `dev` e não sonda nenhum SDK por conta
própria.

```json
{"t": "hello", "proto": 1, "dev": "kinect_v1", "sdk": "1.8.0", "rate": 30,
 "fov": [57.0, 43.0], "depth": [640, 480], "min_dist": 0.8, "max_dist": 4.0,
 "seated": true, "bodies": 2}
```

Só `t`, `proto` e `dev` são obrigatórios. `dev` é `kinect_v1`, `kinect_v2`
ou `sim`. `bodies` vale 6 no Kinect v2, 2 no Kinect v1 e o valor de
`--players` no SimBridge. As bridges de Kinect atuais também mandam
`silhouette`, `shadow_format`, `visual_port` e `visual_session`. A bridge do
Kinect v2, e o SimBridge com `--grip`, mandam `"hand_state": true` porque os
pacotes de corpo deles trazem o formato da mão. A bridge do Kinect v1 nunca
manda. O jogo ignora campos que não conhece.

### body

Enviado a `rate` Hz, inclusive quando ninguém está rastreado, para o jogo
diferenciar "bridge viva, sem jogador" de "bridge morta".

```json
{"t": "body", "ts": 1737480000123, "tracked": true, "bid": 1,
 "j": {"head": [0.02, 0.61, 2.10, 2], "hand_right": [0.33, -0.01, 1.94, 2]},
 "hs": [1, 2], "hc": [1, 1]}
```

- `ts` é um carimbo de tempo em milissegundos que sempre cresce dentro de uma
  sessão da bridge. O jogo descarta um pacote cujo `ts` não seja mais novo que
  o anterior.
- `bid` é um id de corpo pequeno, local da bridge.
- Cada articulação é `[x, y, z, state]` em metros, no espaço do sensor: `+X`
  para a direita do jogador, `+Y` para cima, `+Z` para longe do sensor.
  `state` é 0 sem rastreamento, 1 inferido, 2 rastreado.
- Com `tracked` falso, `j`, `hs` e `hc` não vêm. Uma articulação que o
  aparelho não fornece fica de fora, nunca vem como null.
- `hs` e `hc` são opcionais e trazem a mão esquerda primeiro. `hs` é 0
  desconhecido, 1 aberta, 2 fechada, 3 laço. `hc` é 0 confiança baixa ou 1
  alta. A bridge do v2 converte `Body.HandLeftState`, `Body.HandRightState`,
  `Body.HandLeftConfidence` e `Body.HandRightConfidence`; `NotTracked` vira 0.
  Um jogo que ignora os dois campos continua funcionando.

### mbody

Só é enviado quando a bridge roda com `--multi`. Depois do pacote `body` do
corpo travado, a bridge manda um `mbody` para cada corpo rastreado, incluindo
o travado, com o mesmo `ts`:

```json
{"t":"mbody","ts":1737480000123,"bid":3,"i":0,"n":2,"j":{"head":[0.02,0.61,2.1,2]},"hs":[1,2],"hc":[1,1]}
{"t":"mbody","ts":1737480000123,"bid":1,"i":1,"n":2,"j":{"head":[-0.61,0.6,2.4,2]},"hs":[0,1],"hc":[0,1]}
```

Um quadro está completo quando chegam os valores de `i` de 0 a `n - 1`. Um
quadro sem ninguém rastreado leva um marcador só,
`{"t":"mbody","ts":...,"n":0}`. Cada `mbody` traz o `hs` e o `hc` do próprio
corpo. O maior `mbody`, com as onze articulações e os dois campos de mão, tem
uns 545 bytes.

### Imagem de sombras (KSV1)

As bridges atuais de Kinect v1 e v2 montam uma imagem de rótulos L8 de
1280x720 a partir da segmentação de profundidade. O rótulo 0 é o fundo e os
rótulos de 1 a 6 são os corpos. Cada datagrama tem um cabeçalho little-endian
de 56 bytes seguido de até 1100 bytes de dados gzip:

| Posição | Bytes | Valor |
| --- | --- | --- |
| 0 | 4 | ASCII `KSV1` |
| 4 | 8 | Sessão visual |
| 12 | 8 | Carimbo de tempo do quadro, o mesmo de `body` e `mbody` |
| 20 | 4 | Tamanho comprimido do quadro, no máximo 1048576 |
| 24 | 2 | Índice do pedaço |
| 26 | 2 | Total de pedaços |
| 28 | 2 | Largura, 1280 |
| 30 | 2 | Altura, 720 |
| 32 | 24 | Seis ids de corpo, inteiros de 32 bits com sinal. Zero marca um lugar vazio |

O jogo aceita os pedaços em qualquer ordem, decodifica só o quadro completo
mais novo e descarta imagens com mais de 200 ms. Bridges antigas mandam no
lugar uma máscara de bits `silhouette` em JSON, que o jogo ainda lê.

### bye

Enviado num encerramento limpo, para o jogo voltar na hora ao adaptador
alternativo: `{"t": "bye", "dev": "kinect_v2"}`.

## Do jogo para a bridge

Opcional. Uma bridge que ignora estes pacotes continua dentro do protocolo:
`{"t": "ping"}` (respondido com `{"t":"pong"}`),
`{"t": "set_rate", "rate": 30}` e `{"t": "set_seated", "seated": true}`.

## As onze articulações

`head`, `torso`, `hip_center`, `shoulder_left`, `shoulder_right`,
`elbow_left`, `elbow_right`, `wrist_left`, `wrist_right`, `hand_left` e
`hand_right`. As duas gerações de sensor rastreiam as onze. Nada além disso
pode aparecer em `j`. O formato da mão vai em `hs` e `hc`, porque só o Kinect
v2 tem essa informação; no Kinect v1 o dwell faz esse papel.

O jogo considera o jogador rastreado quando `tracked` é verdadeiro e `head`,
`torso` e uma das mãos têm `state` 1 ou mais. O modo sentado do Kinect v1 não
rastreia `Spine` nem `HipCenter`, então a bridge v1 estima os dois a partir
dos ombros e marca como inferidos.

## Tempos limite e supervisão

- Nenhum datagrama por 2,0 s: o jogo considera a bridge morta, passa para o
  próximo adaptador e emite `player_lost`.
- Um `hello` com outro `dev`: o jogo troca de adaptador.
- O supervisor mata uma bridge que fica 3 s sem mandar nada depois de ter
  transmitido, ou que não manda nada nos primeiros 8 s.

Toda bridge aceita `--parent-pid <n>` (sai quando o processo `n` termina),
`--stdin-control` (sai com uma linha `stop` ou com o stdin fechado),
`--verbose` (uma linha de estatísticas por segundo) e `--multi`. Ao fechar, o
jogo escreve `stop`, espera até 0,6 s e então mata a bridge.
