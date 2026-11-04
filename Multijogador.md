[English](Multiplayer)

# Multijogador

O multijogador vem desligado. Ligado, o módulo rastreia vários corpos, dá a
cada jogador sentado um lugar, uma cor e um cursor, e deixa qualquer um deles
apertar um botão de dwell. Um jogo feito para uma pessoa continua funcionando,
porque todas as chamadas de um jogador seguem o lugar principal.

## Lugares por sensor

| Fonte | Lugares |
| --- | --- |
| Kinect v2 | 6 |
| Kinect v1 | 2. O SDK 1.8 só rastreia articulações de dois esqueletos |
| SimBridge | O valor de `--players`, de 1 a 6 |
| Mouse | 1 |

A bridge anuncia o limite em `hello.bodies`. `get_device_max_bodies()` lê
esse valor, e `utfpr_kinect/multiplayer/max_players` (padrão 6) também limita.

## Como ligar

- Aperte F11 no [painel de depuração](Painel-de-Depuracao). A escolha fica
  salva.
- Passe `-- --multiplayer` na linha de comando, para uma execução.
- Chame `UTFKctInputManager.set_multiplayer_enabled(true)`.

O supervisor então reinicia a bridge que ele mesmo abriu, agora com `--multi`.
Uma bridge compilada antes do multijogador sai com código 2 quando recebe essa
flag. O supervisor tenta de novo uma vez sem a flag e mantém essa bridge com um
corpo só durante a sessão.

## O lobby "Jogar juntos"

O `ui/lobby.tscn` (`UTFKctPlayLobby`) chama um jogador de cada vez, sempre para
o menor lugar livre: "Jogador 1, levante a mão!", depois o Jogador 2, e assim
por diante.

- Um jogador entra segurando uma mão rastreada pelo menos 5 cm acima da cabeça
  por 0,6 s. Se dois levantam a mão juntos, os dois ganham lugar.
- Quando um jogador se afasta, o lugar mostra "Volte aqui" por 1,5 s e depois
  fica livre.
- "Começar" fica disponível quando um lugar é ocupado, e qualquer jogador
  sentado pode segurar a mão nele. "Voltar" e Esc saem.
- Cada cartão mostra a cor do lugar, um selo `P1` e o estado (Livre, Entrou,
  Volte aqui), para ninguém precisar diferenciar cores.
- Todos os avisos passam pelo gancho de narração. Veja
  [Ganchos do host](Ganchos-do-Host).

O lobby nunca troca de cena. Ele emite `closed(start: bool)`. "Começar" mantém
os lugares. "Voltar" libera os lugares e devolve o multijogador ao estado
anterior.

Novos jogadores só entram enquanto a porta de entrada está aberta. O lobby abre
com `open_lobby_session()` e fecha com `close_lobby_session(start)`. Durante o
desenvolvimento, `-- --accept-joins` deixa a porta aberta sem o lobby.

## Modos de entrada

Shift+F11 alterna o modo, `-- --join-mode=` define para uma execução, e
`set_join_mode()` define pelo código.

| Modo | O jogador entra |
| --- | --- |
| `raise_hand` | Segurando uma mão rastreada acima da cabeça por 0,6 s. É o padrão |
| `stand_still` | Ficando dentro da área de jogo (de 1,0 a 3,5 m do sensor, até 1 m do centro) sem se mover mais de 12 cm por 2 s, com uma mão rastreada esticada à frente do tronco e acima do quadril. Funciona sentado ou em cadeira de rodas |
| `either` | O que terminar primeiro |

O aviso do lobby sempre diz "levante a mão", mesmo no modo `stand_still`.

## Ponteiros

Os menus percorrem `UTFKctInputManager.get_pointer_ids()`. Sem ninguém
sentado, a lista é `[&"left", &"right"]`. Com lugares ocupados, vêm os
ponteiros de cada jogador sentado, na ordem dos lugares. Todas as chamadas por
mão aceitam esses ids.

| Modo de cursor | Ponteiros por jogador |
| --- | --- |
| `follow` (padrão) | Um: de `&"p1"` a `&"p6"`. Segue uma mão e troca depois que essa mão fica 0,4 s sem conseguir apontar enquanto a outra consegue |
| `both_hands` | Dois: `&"pN_left"` e `&"pN_right"` |

O jogador troca o modo no botão "Ponteiros em grupo", e
`-- --cursor-mode=follow` ou `both_hands` sobrescreve por uma execução.

O menor lugar ocupado é o principal. `get_player_state()`,
`get_hand_cursor()` com `&"left"` e `&"right"` e os gestos seguem o jogador
principal. Quando ele sai, o próximo lugar ocupado assume.

## A lista de jogadores

`UTFKctInputManager.get_roster()` devolve um `UTFKctPlayerRoster` com lugares
`UTFKctPlayerSlot`.

```gdscript
func _ready() -> void:
	UTFKctInputManager.roster_player_joined.connect(_on_joined)

func _on_joined(slot: UTFKctPlayerSlot) -> void:
	print("%s joined on body %d" % [slot.label, slot.body_id])

func _process(_delta: float) -> void:
	var shared := UTFKctAccessibilityManager.get_profile()
	for slot in UTFKctInputManager.get_roster().get_active_slots():
		var cursor := slot.normalize_joint(UTFKctGenericJoint.Id.HAND_RIGHT, shared)
```

Cada lugar tem `index`, `label` (de `P1` a `P6`), `color` (cores
Okabe-Ito), `status` (`EMPTY`, `ACTIVE` ou `LOST`), `body_id` e `state`, o
`UTFKctPlayerInputState` mais recente daquele corpo, em metros crus.
`normalize_joint(id, shared)` devolve (-1, -1) quando o lugar não está ativo.

Métodos da lista: `get_slots()`, `get_active_slots()`, `get_slot(index)`,
`get_slot_for_body(body_id)`, `active_count()`, `occupied_count()`,
`is_full()` e `get_join_progress()`, que liga cada corpo esperando a um valor
de 0 a 1 para um anel de entrada.

Dois jogadores podem se cruzar sem trocar de lugar, porque os dois SDKs mantêm
o id do corpo num cruzamento. Quando o sensor dá um id novo depois de uma
oclusão completa, o lugar fica com o corpo livre mais próximo, a até 0,45 m de
onde o jogador foi visto pela última vez.

## Limites conhecidos

- O modo `--multi` das bridges de sensor compila, mas ainda não rodou com um
  sensor de verdade. O SimBridge verifica esse modo no tráfego UDP.
- A calibração é compartilhada. Calibrar por jogador exige uma captura que leia
  um lugar só, e salvar exige uma identidade que dure além da sessão.
- A recuperação de lugar usa só a posição. Quem pisar no lugar de um jogador
  perdido dentro dos 1,5 s de tolerância fica com aquele lugar.

Referência completa, em inglês:
[`docs/MULTIPLAYER.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/MULTIPLAYER.md).
