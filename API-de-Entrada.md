[English](Input-API)

# API de entrada

O `UTFKctInputManager` (`core/input_manager.gd`) é um autoload. Ele escolhe a
fonte de entrada, filtra as articulações, roda os gestos e entrega para a sua
cena os mesmos números, venham de um Kinect v1, de um Kinect v2, do SimBridge
ou do mouse. A sua cena conversa com ele e com nada abaixo dele.

```
bridge process -> input adapter -> UTFKctInputManager -> UTFKctAccessibilityManager -> sua cena
```

Ele roda com `process_priority = -100`, então os valores já estão atualizados
quando o seu `_process()` lê. A referência completa, em inglês, está em
[`docs/KINECT_INTEGRATION.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#read-input-in-a-scene).

## Espaços de coordenadas

| Espaço | Faixa | Eixos | Quem devolve |
| --- | --- | --- | --- |
| Metros do sensor | metros | `+X` direita do jogador, `+Y` para cima, `+Z` para longe do sensor | `get_player_state()` |
| Normalizado | 0 a 1 | x para a direita do jogador, y para cima | `get_hand_cursor(hand)` |
| Tela | pixels | x para a direita, y para baixo | `UTFKctHandCursor.to_screen(normalized, viewport_size)` |

Os valores normalizados são relativos ao corpo. O `UTFKctAccessibilityManager`
mede cada mão a partir do centro dos ombros, ajusta pelos limites calibrados e
limita o resultado entre 0 e 1.

## Mãos e ponteiros

| Método | Devolve |
| --- | --- |
| `get_hand_ids() -> Array[StringName]` | `[&"left", &"right"]`, as mãos do próprio jogador |
| `get_pointer_ids() -> Array[StringName]` | As mãos, com um jogador só. Com lugares ocupados, um ou dois ponteiros por jogador sentado |
| `is_hand_tracked(hand: StringName) -> bool` | Verdadeiro enquanto a articulação daquela mão está `TRACKED` |
| `is_any_hand_tracked() -> bool` | Verdadeiro quando pelo menos uma mão está `TRACKED` |
| `is_hand_resting(hand: StringName) -> bool` | Verdadeiro enquanto a mão está caída ao lado do corpo |
| `is_hand_pointing(hand: StringName) -> bool` | `TRACKED` e sem estar em repouso. Só uma mão apontando carrega um dwell |
| `is_hand_present(hand: StringName) -> bool` | Apontando, ou congelada há menos de `HAND_GRACE_SECONDS` (0,6 s) |
| `is_hand_visible(hand: StringName) -> bool` | Se vale desenhar um cursor para essa mão |
| `get_hand_cursor(hand: StringName) -> Vector2` | O cursor de 0 a 1, calibrado e suavizado. Congela enquanto a mão não está `TRACKED` |

Todos os métodos por mão também aceitam os ids de `get_pointer_ids()`.

## Rastreamento e fonte

| Método ou sinal | Significado |
| --- | --- |
| `is_player_tracked() -> bool` | Há um corpo rastreado agora |
| `signal player_detected()` | Um corpo passou a ser rastreado |
| `signal player_lost()` | O corpo rastreado foi perdido |
| `signal adapter_changed(source_id: StringName)` | A fonte ativa mudou |
| `get_active_source() -> StringName` | `&"kinect_v2"`, `&"kinect_v1"` ou `&"mouse_keyboard"` |
| `get_roster_source() -> StringName` | A fonte que a lista de jogadores lê. Continua sendo o Kinect enquanto o mouse está no controle |
| `get_device_info() -> Dictionary` | Os campos do `hello` da bridge, como `dev`, `rate`, `fov`, `min_dist` e `seated`, mais `smoothing_default` |
| `get_control_state() -> StringName` | `CONTROL_KINECT` ou `CONTROL_MOUSE` |
| `signal control_state_changed(state: StringName)` | O controle passou do sensor para o mouse, ou o contrário |
| `is_mouse_ignored() -> bool` | Verdadeiro enquanto o sensor está no controle e os eventos do mouse são descartados |

Os sinais só avisam mudanças. Leia `is_player_tracked()` uma vez no `_ready()`
também. O SimBridge aparece como uma das fontes Kinect.

## Articulações

`get_player_state() -> UTFKctPlayerInputState` devolve o quadro atual. Trate o
estado como somente leitura: o manager troca o objeto a cada quadro.

```gdscript
var state := UTFKctInputManager.get_player_state()
var head := state.get_joint(UTFKctGenericJoint.Id.HEAD)
if head != null and head.tracking == UTFKctGenericJoint.Tracking.TRACKED:
	print(head.position)
```

- `UTFKctGenericJoint.Id` tem onze articulações: `HEAD`, `TORSO`,
  `HIP_CENTER`, `SHOULDER_LEFT`, `SHOULDER_RIGHT`, `ELBOW_LEFT`,
  `ELBOW_RIGHT`, `WRIST_LEFT`, `WRIST_RIGHT`, `HAND_LEFT` e `HAND_RIGHT`.
- `UTFKctGenericJoint.Tracking` é `NOT_TRACKED` (0), `INFERRED` (1) ou
  `TRACKED` (2). `UTFKctJointData.is_usable()` é verdadeiro para os dois
  últimos.
- `get_joint(id)` devolve null quando a articulação não veio.
- `state.player_tracked`, `state.body_id`, `state.source_id` e
  `state.timestamp_ms` descrevem o quadro.
- `state.shoulder_center()` usa um ombro só, ou o tronco, quando falta algum
  dado.

Com uma fonte Kinect, um filtro One Euro (`core/hand_motion_filter.gd`) roda
em todas as articulações. Uma articulação inferida fica parada na última
posição rastreada. A força padrão é 0,35 no Kinect v1 e 0,20 no Kinect v2.

## Gestos

| Sinal | Significado |
| --- | --- |
| `swipe_left()`, `swipe_right()` | Um movimento lateral rápido que passa do limite de deslizar do perfil |
| `lean_changed(direction: int)` | O tronco inclina: -1 esquerda, 1 direita, 0 de volta ao centro |

Deslizar e inclinar usam uma mão escolhida pelo manager: a direita, até ela
ficar 0,4 s sem conseguir apontar enquanto a esquerda consegue. Nunca torne a
inclinação obrigatória para jogar.

## Dwell

| Método ou sinal | Significado |
| --- | --- |
| `set_hand_owner(hand: StringName, target_id: StringName) -> bool` | Reserva uma mão para um alvo, ou libera com `&""`. Falso enquanto outra mão segura o alvo |
| `get_hand_owner(hand: StringName) -> StringName` | O alvo que essa mão segura |
| `get_target_hand(target_id: StringName) -> StringName` | A mão que segura esse alvo |
| `get_hand_dwell_progress(hand: StringName) -> float` | De 0 a 1 ao longo do tempo de dwell do perfil |
| `hand_dwell_started`, `hand_dwell_progress_changed`, `hand_dwell_completed`, `hand_dwell_cancelled` | Todos levam `(hand, target_id)`. O de progresso leva também `progress: float` |

[Dwell e componentes de interface](Dwell-e-Componentes-de-Interface) mostra o
laço de reserva.

## Formato da mão

O Kinect v2 informa se a mão está aberta, fechada ou em laço. O Kinect v1 não
informa. Todo jogo precisa rodar com um Kinect v1, um Kinect v2 ou o mouse,
então agarrar é um atalho opcional e o dwell continua sendo a entrada que
funciona em todo lugar.

| Método, sinal ou constante | Significado |
| --- | --- |
| `supports_hand_states() -> bool` | Verdadeiro quando a fonte por trás de `get_pointer_ids()` informa formatos: uma bridge do Kinect v2 (ou o SimBridge com `--grip`) que anunciou `hand_state`, ou o mouse. Falso no Kinect v1. Durante o controle pelo mouse, responde pelo mouse |
| `supports_hand_states_for(pointer: StringName) -> bool` | O mesmo para um ponteiro. Falso para um ponteiro que não está em `get_pointer_ids()` |
| `get_hand_state(pointer: StringName) -> int` | O formato já filtrado de `&"left"`, `&"right"` ou de um ponteiro de assento, como `&"p1"` ou `&"p2_left"` |
| `is_hand_closed(pointer: StringName) -> bool` | O formato é `HAND_STATE_CLOSED` |
| `signal hand_state_changed(pointer: StringName, state: int)` | Dispara uma vez a cada mudança filtrada, inclusive na volta para desconhecido. Só ponteiros visíveis disparam, e um ponteiro que some segurando um formato dispara `HAND_STATE_UNKNOWN` antes |
| `HAND_STATE_UNKNOWN`, `HAND_STATE_OPEN`, `HAND_STATE_CLOSED`, `HAND_STATE_LASSO` | 0, 1, 2, 3 |

`get_hand_state` devolve `HAND_STATE_UNKNOWN` quando a fonte não informa
formatos, quando ninguém está rastreado, enquanto a mão descansa e para um
ponteiro que não está em `get_pointer_ids()`. Um formato novo é informado
depois de `HAND_STATE_HOLD_SECONDS` (0,1 s) de leituras com confiança alta,
então um punho que pisca nunca dispara duas vezes; quadros incertos no meio só
pausam essa contagem. Quadros que não confirmam o formato atual somam dúvida,
e `HAND_STATE_LOW_CONFIDENCE_HOLD_SECONDS` (0,3 s) de dúvida o levam para
desconhecido. No modo de seguir, um ponteiro de assento que passa para a outra
mão recomeça em desconhecido. Com o mouse, segurar o botão esquerdo fecha
`&"right"` na hora; um ponteiro de assento movido pelo mouse continua passando
pelo filtro.

Mantenha o dwell em todo alvo e trate um punho fechado sobre o alvo reservado
como um atalho para apertar:

```gdscript
func _on_hand_state_changed(pointer: StringName, state: int) -> void:
	if state == UTFKctInputManager.HAND_STATE_CLOSED \
			and UTFKctInputManager.get_hand_owner(pointer) == &"crate":
		pick_up()  # também chamada por hand_dwell_completed; ignora a segunda chamada
```

Mostre uma dica do tipo "feche a mão" só enquanto `supports_hand_states()`
for verdadeiro. O guia completo está em
[`docs/KINECT_INTEGRATION.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#hand-shapes).

## Sombras

`get_shadow_frame() -> Dictionary` devolve a imagem de rótulos composta mais
recente, de 1280x720, ou `{}` quando a fonte não tem imagem. As chaves são
`image` (`FORMAT_L8`), `body_ids`, `tracked_body_ids`, `visible_labels`,
`timestamp_ms`, `sensor_timestamp_ms` e `session`. O rótulo 0 é o fundo e os
rótulos de 1 a 6 são os corpos. A imagem expira depois de 200 ms, e o mouse e o
SimBridge nunca mandam imagem, então trate `{}` a cada quadro.

`get_player_silhouette()` e `get_player_silhouettes()` devolvem as máscaras
de bits antigas, de 64x53, das bridges anteriores à imagem composta.

## Multijogador

| Método ou sinal | Significado |
| --- | --- |
| `get_roster() -> UTFKctPlayerRoster` | Os lugares |
| `is_multiplayer_enabled() -> bool`, `set_multiplayer_enabled(enabled: bool, persist: bool = false)` | Liga ou desliga a lista de jogadores |
| `get_join_mode() -> StringName`, `set_join_mode(mode: StringName, persist: bool = false) -> bool`, `cycle_join_mode(persist: bool = false) -> StringName` | Como um jogador novo entra |
| `get_cursor_mode() -> StringName`, `set_cursor_mode(mode: StringName, persist: bool = false) -> bool` | `follow` ou `both_hands` |
| `get_max_players() -> int`, `set_max_players(count: int)`, `get_device_max_bodies() -> int` | Limites de lugares |
| `open_lobby_session()`, `close_lobby_session(start: bool)`, `is_lobby_open() -> bool` | A sessão de entrada do lobby |
| `set_accepting_joins(accepting: bool)`, `is_accepting_joins() -> bool` | A porta de entrada de jogadores |
| `get_lead_slot() -> int`, `get_pointer_slot(pointer)`, `get_pointer_hand(pointer)`, `get_pointer_color(pointer)`, `get_pointer_label(pointer)` | Consultas de lugar e ponteiro |
| `roster_player_joined`, `roster_player_left`, `roster_player_lost`, `roster_player_restored` | Todos levam o `UTFKctPlayerSlot` |
| `roster_slot_changed(slot, old_body_id)`, `multiplayer_changed`, `join_mode_changed`, `cursor_mode_changed`, `pointers_changed`, `accepting_joins_changed` | Mudanças de estado |

Veja [Multijogador](Multijogador).
