[English](Quick-Start)

# Início rápido

Neste tutorial vamos montar uma cena com dois cursores de mão, um botão
Começar que o jogador aperta segurando a mão parada e um aviso quando não há
ninguém na frente do sensor. A cena roda com Kinect ou com mouse.

Antes de começar, [instale o addon e ative o plugin](Instalacao).

## 1. Crie a cena

1. Crie uma cena nova com um `Control` na raiz, chamado `Main`. Coloque o
   layout em **Full Rect** (retângulo completo).
2. Anexe um script novo, `main.gd`.
3. Instancie `res://addons/utfpr_kinect/ui/cursor.tscn` como filho. Esse é o
   `UTFKctHandCursor`: ele desenha um cursor por mão com o anel de dwell, e um
   por jogador sentado no multijogador.

## 2. Coloque um botão de dwell

1. Adicione um nó filho do tipo `UTFKctDwellTile`. Ele é um
   `PanelContainer` e nunca fica menor que 280x280 px.
2. Chame o nó de `StartTile` e preencha **Target Id** com `start` no Inspetor.
3. Coloque um `Label` dentro dele com o texto `Começar`.
4. Adicione ao `Main` um `Label` chamado `LostLabel` com o texto
   `Fique na frente do sensor`.

Para usar o visual do módulo, aplique no `Main` o tema
`res://addons/utfpr_kinect/ui/theme/utfpr_kinect_theme.tres`.

## 3. Escreva o script

```gdscript
extends Control

@onready var _start: UTFKctDwellTile = $StartTile
@onready var _lost: Label = $LostLabel


func _ready() -> void:
	UTFKctDebugOverlay.install(get_tree())
	UTFKctAccessibilityManager.load_profile()
	UTFKctInputManager.player_detected.connect(_on_tracking_changed)
	UTFKctInputManager.player_lost.connect(_on_tracking_changed)
	_start.activated.connect(_on_start)
	_on_tracking_changed()


func _on_tracking_changed() -> void:
	_lost.visible = not UTFKctInputManager.is_player_tracked()


func _on_start() -> void:
	print("Start pressed")
```

- `UTFKctDebugOverlay.install()` ativa o F1. Um jogo costuma chamar isso uma
  vez na cena de boot, e chamar de novo não causa problema.
- `load_profile()` lê o alcance calibrado do jogador. Sem ele, vale o perfil
  padrão.
- Os sinais de rastreamento só avisam mudanças, então a última linha lê o
  estado atual uma vez.

## 4. Rode

Aperte F6. Sem sensor, o mouse move o cursor da mão direita. Segure o cursor
sobre Começar. O anel enche em 1,4 s e o painel Saída mostra `Start pressed`.

Para testar o caminho do Kinect sem sensor, rode a cena com o SimBridge:

```
godot --path . res://main.tscn -- --bridge-variant=sim
```

Com um sensor conectado, o addon inicia a bridge certa sozinho.

## 5. Leia as mãos você mesmo

A jogabilidade quase sempre precisa da posição crua dos cursores. Leia em
`_process()`. O `UTFKctInputManager` roda com `process_priority = -100`, então
os valores já estão atualizados para o quadro atual.

```gdscript
func _process(_delta: float) -> void:
	for hand in UTFKctInputManager.get_hand_ids():
		if UTFKctInputManager.is_hand_tracked(hand):
			var point := UTFKctHandCursor.to_screen(UTFKctInputManager.get_hand_cursor(hand), size)
			_hit_test(hand, point)
```

`get_hand_cursor()` vai de 0 a 1 com o y para cima. `to_screen()` inverte o y
e mantém o x, então a tela espelha o jogador. Não inverta o x.

Só pontue com dados `TRACKED`. `is_hand_tracked()` fica falso quando o sensor
está chutando a posição da mão, por exemplo quando ela está atrás do corpo.

## Para onde ir depois

- `examples/four_corners/` é um jogo pequeno e completo: tocar os quatro
  cantos com a mão esquerda e depois com a direita. O
  [passo a passo](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#walkthrough-the-four-corners-example),
  em inglês, monta o exemplo linha por linha.
- A [API de entrada](API-de-Entrada) lista todas as chamadas.
- [Ganchos do host](Ganchos-do-Host) mostra como passar para as telas do
  módulo os seus textos, a sua voz e os seus sons.
