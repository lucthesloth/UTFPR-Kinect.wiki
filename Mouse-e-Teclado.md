[English](Mouse-Fallback)

# Mouse e teclado

Dá para criar e testar uma cena de Kinect sem sensor nenhum. O adaptador de
mouse e teclado (`core/adapters/mouse_keyboard_adapter.gd`) está sempre
disponível e assume sempre que nenhuma bridge está transmitindo. A sua cena lê
esse adaptador pelas mesmas chamadas do `UTFKctInputManager`.

## O que o mouse faz

O adaptador monta um tronco sintético, em metros, a partir da posição do
ponteiro e manda esse corpo pelo caminho normal. Calibração, filtragem, dwell e
gestos de deslizar funcionam com ele.

- O ponteiro controla só o braço direito. `is_hand_tracked(&"left")` fica
  falso e a mão esquerda nunca ganha cursor.
- Segurar o botão esquerdo do mouse levanta a mão esquerda acima da cabeça.
  Esse gesto só existe para a regra de entrada do multijogador, para o mouse
  conseguir ocupar o lugar do Jogador 1 no lobby.
- A cabeça sintética fica 6 cm acima do ponto mais alto que a mão que aponta
  alcança (`HEAD_CLEARANCE`), então o ponteiro nunca conta como mão
  levantada.
- Sem Kinect conectado o jogador está sempre rastreado, então `player_lost`
  nunca dispara.
- A ou a seta para a esquerda, e D ou a seta para a direita
  (`debug_swipe_left` e `debug_swipe_right`), movem a mão para o lado rápido o
  bastante para disparar um gesto de deslizar.
- Não há imagem de sombras.
- `get_active_source()` devolve `&"mouse_keyboard"`
  (`UTFKctInputAdapter.SOURCE_MOUSE`).

Uma cena que precisa da mão esquerda tem que oferecer um substituto próprio.
O exemplo dos quatro cantos troca o rótulo da mão do mouse quando você aperta
Tab:

```gdscript
if UTFKctInputManager.get_active_source() == UTFKctInputAdapter.SOURCE_MOUSE and normalized.has(&"right"):
	normalized = {_mouse_plays: normalized[&"right"]}
```

## O mouse com um Kinect conectado

Com um adaptador de Kinect ativo, o `UTFKctInputManager` passa o controle
entre o sensor e o mouse. `get_control_state()` devolve `CONTROL_KINECT` ou
`CONTROL_MOUSE`, e `control_state_changed` dispara a cada troca.

| O controle vai para | Quando |
| --- | --- |
| Kinect | Um corpo rastreado tem pelo menos uma mão `TRACKED` e o mouse não se mexeu nem clicou por `CONTROL_MOUSE_STILL_SECONDS` (1,5 s) |
| Mouse | Nenhuma mão do Kinect aparece na tela há `CONTROL_HANDS_GONE_SECONDS` (1 s), algum botão do mouse é apertado, ou o mouse anda `CONTROL_MOUSE_TRAVEL_FRACTION` (4%) da diagonal da tela em até 0,5 s |

- Enquanto o Kinect está no controle, o cursor do sistema some e o
  `UTFKctInputManager._input` descarta todos os eventos do mouse. O clique que
  toma o controle também é descartado. Um esbarrão de poucos pixels na mesa
  não conta.
- Enquanto o mouse está no controle, o adaptador do Kinect continua ativo. A
  lista de jogadores segue lendo os corpos do Kinect, `get_roster_source()`
  continua apontando o sensor, e os lugares sobrevivem à troca nos dois
  sentidos.
- Se o controle passa para o mouse sem ninguém mexer nele, ninguém fica
  rastreado até o mouse se mover ou clicar. É o mesmo que um Kinect sem
  ninguém na frente.

O `_input` roda na ordem inversa da árvore, então o `_input` da sua cena vê o
evento do mouse antes de o manager descartar. Se a sua cena lê botões do mouse
no `_input`, confira `UTFKctInputManager.is_mouse_ignored()` antes.

## SimBridge, a outra opção

O mouse não passa pelo adaptador do Kinect. Para testar o caminho do Kinect
sem sensor, rode o SimBridge com `-- --bridge-variant=sim`. Ele manda um
esqueleto sintético sentado pelo protocolo de verdade. Veja
[Bridges do sensor](Bridges-do-Sensor#simbridge).

Referência completa, em inglês:
[`docs/KINECT_INTEGRATION.md`, Work without a sensor](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#work-without-a-sensor).
