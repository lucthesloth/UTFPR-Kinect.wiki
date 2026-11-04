[English](Dwell-and-UI-Components)

# Dwell e componentes de interface

Dwell é o único gesto de seleção do módulo. O jogador segura a mão parada sobre
um alvo, um anel enche e o alvo dispara. O tempo é o `dwell_duration` do
perfil, 1,4 s por padrão. Nenhuma tela do módulo precisa de clique do mouse.

## Reserve uma mão você mesmo

O `UTFKctInputManager` roda um dwell por mão ou ponteiro. Um alvo reserva a
mão enquanto ela está em cima dele e libera com um id vazio. Um alvo pertence a
uma mão por vez, então duas mãos no mesmo botão não apertam duas vezes.

```gdscript
const BUTTON_ID := &"my_button"

func _process(_delta: float) -> void:
	for hand in UTFKctInputManager.get_pointer_ids():
		var point := UTFKctHandCursor.to_screen(UTFKctInputManager.get_hand_cursor(hand), size)
		var over := UTFKctInputManager.is_hand_present(hand) and button_rect.has_point(point)
		if over and UTFKctInputManager.get_target_hand(BUTTON_ID).is_empty():
			UTFKctInputManager.set_hand_owner(hand, BUTTON_ID)
		elif not over and UTFKctInputManager.get_hand_owner(hand) == BUTTON_ID:
			UTFKctInputManager.set_hand_owner(hand, &"")

func _exit_tree() -> void:
	var hand := UTFKctInputManager.get_target_hand(BUTTON_ID)
	if not hand.is_empty():
		UTFKctInputManager.set_hand_owner(hand, &"")
```

Libere todas as mãos no `_exit_tree()`, porque o `UTFKctInputManager`
continua vivo depois que a sua cena sai. Depois conecte
`hand_dwell_completed(hand, target_id)` e confira o `target_id`. O progresso
só anda enquanto a mão dona aponta, ou seja, está `TRACKED` e levantada.

## UTFKctDwellTile

O `ui/dwell_tile.gd` faz esse laço por você. Ele estende `PanelContainer`.

| Membro | Significado |
| --- | --- |
| `@export var target_id: StringName` | O id do dwell. Precisa ser único entre os botões vivos |
| `@export var enabled: bool` | Falso ignora todas as mãos. Também existe `set_enabled(value)` |
| `@export var kind: Kind` | `SETTING`, `NAV`, `PRIMARY` ou `CHOICE`. Escolhe a variação do tema |
| `var selected: bool` | Desenha uma borda fixa e um selo de confirmação, para o valor atual de um seletor |
| `signal activated()` | O dwell terminou |
| `signal focus_changed(focused: bool)` | Uma mão entrou ou saiu do botão |
| `is_focused()`, `is_armed()`, `has_hand(hand)`, `contains_hand(hand)` | Consultas de estado |

As regras que ele segue:

- O botão nunca fica menor que `MINIMUM_SIDE` (280 px) e aceita uma mão até
  `EDGE_FORGIVENESS` (24 px) fora da borda.
- Um botão novo ignora as mãos por `ARM_DELAY` (0,35 s) e só fica pronto
  depois que todas as mãos saem dele. Uma página que aparece debaixo de uma
  mão levantada não dispara na hora.
- O primeiro ponteiro que começa a carregar vira o dono. Os outros só acendem
  o anel de foco, e um deles assume quando o dono sai.
- Uma mão caída ao lado do corpo é ignorada.

## UTFKctDwellProgress

O `ui/dwell_progress.gd` é um anel `Sprite2D` com 21 quadros. Ele escolhe o
quadro pelo progresso, não por um relógio, então o anel volta quando uma mão
trêmula perde terreno. Uma bolinha marca a ponta do arco, assim o anel pode ser
lido sem depender de cor.

- `@export var only_target: StringName`: mostra um alvo só. Vazio segue
  qualquer alvo.
- `@export var only_hand: StringName`: mostra um ponteiro só, como `&"left"`
  ou `&"p2_left"`. Defina antes de o anel entrar na árvore.
- `set_progress(progress: float)` e `frame_for_progress(progress) -> int`
  controlam o anel manualmente.

## UTFKctHandCursor

O `ui/cursor.tscn` é um `CanvasLayer` que desenha um cursor por ponteiro, cada
um com seu anel de dwell. A mão esquerda é a arte da direita espelhada. O
cursor de um jogador sentado ganha a cor do lugar e um selo de `P1` a `P6`,
para ninguém depender só da cor. Uma mão congelada aparece com metade da
opacidade, uma mão em repouso com 0,3, e uma mão sumida por mais que o tempo de
tolerância some da tela. Quando ninguém está rastreado, uma dica substitui os
cursores depois de 0,6 s.

Ele também tem as funções estáticas que toda cena usa:

- `UTFKctHandCursor.to_screen(normalized: Vector2, viewport_size: Vector2) -> Vector2`
- `UTFKctHandCursor.to_normalized(point: Vector2, viewport_size: Vector2) -> Vector2`

## Telas prontas

Nenhuma tela troca de cena. Cada uma emite um sinal e o seu jogo decide para
onde ir.

| Cena | Classe | Sinais |
| --- | --- | --- |
| `ui/calibration.tscn` | `UTFKctCalibrationUI` | `finished(skipped: bool)` |
| `ui/accessibility_ui.tscn` | `UTFKctAccessibilityUI` | `closed()`, `calibration_requested()`, `defaults_restored()` |
| `ui/lobby.tscn` | `UTFKctPlayLobby` | `closed(start: bool)` |
| `ui/cursor.tscn` | `UTFKctHandCursor` | nenhum |

Se nada estiver conectado quando a calibração termina ou o lobby fecha, a tela
fica onde está e registra um aviso com o nome do sinal.

## Adicione botões à tela de ajustes

O `UTFKctAccessibilityUI` tem duas páginas, `PAGE_SETTINGS` e `PAGE_ACTIONS`.
O seu jogo pode colocar botões nelas e criar páginas próprias:

```gdscript
var panel := $Panel as UTFKctAccessibilityUI
var look := panel.add_page(&"ui.accessibility.subtitle_look", 2)
panel.add_tile(UTFKctAccessibilityUI.PAGE_ACTIONS, {
	"id": &"acc_look", "role": &"action", "icon": "res://icons/leaf.svg",
	"opens_page": look,
})
panel.add_tile(look, {
	"id": &"acc_trail", "role": &"setting", "icon": "res://icons/comet.svg",
	"state": func() -> Dictionary: return {"label": trail_name(), "index": trail},
	"choices": trail_choices,
	"choose": set_trail,
})
```

- `add_page(subtitle_key: StringName, columns: int = 3) -> int` devolve o
  índice da página nova. Uma página do host ganha os próprios botões de voltar
  e de concluir.
- `add_tile(page: int, entry: Dictionary, position: int = -1)` coloca o botão
  naquela posição da grade, ou no fim com `-1`.
- `role` é `setting` (abre um seletor), `toggle` (alterna com um dwell) ou
  `action` (faz uma coisa).
- Um `setting` precisa de `state`, `choices` e `choose`. Um `toggle` precisa
  de `value` e `toggle`. Uma `action` precisa de `activate` ou `opens_page`.

A tabela completa de chaves está em
[`docs/KINECT_INTEGRATION.md`, Add your own settings](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#add-your-own-settings),
em inglês.

## Mude o visual

Aponte `utfpr_kinect/ui/theme` para o seu tema, ou deixe vazio para herdar o
tema do projeto. Um tema próprio precisa de todas as variações que as telas
leem: `TileSetting`, `TileNav`, `TilePrimary`, `TileChoice`, os tipos de
label, os chips, `Card`, `DwellBar` e as cores de `GameColors`. O
`ui/theme/utfpr_kinect_theme.tres` tem todas, então copie esse arquivo como
ponto de partida. A lista completa está em
[`docs/KINECT_INTEGRATION.md`, Change the look](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#change-the-look).
