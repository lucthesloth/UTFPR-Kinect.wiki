[English](Host-Hooks)

# Ganchos do host

O módulo nunca cita o seu jogo pelo nome. As telas pedem textos, narração e
sons ao `UTFKctHost` (`core/host.gd`). Cada pedido passa por um gancho (hook),
e o seu jogo troca os ganchos que quiser. Um jogo que não troca nenhum recebe
telas funcionando, sem som e com os textos do próprio módulo.

## Os ganchos

Troque um gancho com
`UTFKctHost.set_hook(hook: StringName, callable: Callable)`. Um `Callable`
inválido devolve o padrão.

| Gancho | Chamado como | Padrão |
| --- | --- | --- |
| `HOOK_TEXT` | `text(key) -> String` | As tabelas do módulo em `locales/<code>.json`: o idioma atual, depois o inglês, depois a própria chave |
| `HOOK_HAS_TEXT` | `has_text(key) -> bool` | Se essas tabelas têm a chave |
| `HOOK_PLAY_INSTRUCTION` | `play_instruction(id)` | Silencioso |
| `HOOK_STOP_INSTRUCTION` | `stop_instruction()` | Silencioso |
| `HOOK_SET_NARRATION_ENABLED` | `set_narration_enabled(on)` | Não faz nada. Nenhuma tela do módulo chama ainda |
| `HOOK_PLAY_SFX` | `play_sfx(id)` | Silencioso |

Este script imprime os pedidos de narração. Coloque-o num nó da cena inicial
para testar um gancho sem um serviço de áudio:

```gdscript
extends Node

func _ready() -> void:
	UTFKctHost.set_hook(UTFKctHost.HOOK_PLAY_INSTRUCTION, _print_instruction)

func _print_instruction(id: StringName) -> void:
	print(UTFKctHost.narration_text(id))
```

`get_hooks()` e `set_hooks(hooks)` salvam e restauram todos os ganchos, e
`reset()` limpa tudo. Os testes usam essas funções.

## Narração

Os ids de narração dizem o que está acontecendo: `calibrate_left`,
`calibrate_right`, `calibrate_up`, `calibrate_down`, `lobby_intro`, de
`lobby_raise_p1` a `lobby_raise_p6`, de `lobby_joined_p1` a
`lobby_joined_p6`, `lobby_ready` e `lobby_full`.

- `UTFKctHost.NARRATION_KEYS` liga cada id à chave de texto que a tela mostra.
- `UTFKctHost.narration_key(id) -> String` devolve essa chave, ou `""`.
- `UTFKctHost.narration_text(id) -> String` devolve as palavras pelo seu
  gancho de texto.

Um gancho de leitura em voz alta que fala `narration_text(id)` diz exatamente
o que está na tela. O seu gancho também pode dizer outra coisa para um id, ou
tocar uma gravação. O lobby chama `stop_instruction()` antes de um anúncio
novo, então mesmo uma fila que nunca interrompe continua em sincronia. No lobby
em português, por exemplo, `lobby_raise_p1` vira "Jogador 1, levante a mão!".

## Idioma

O gancho de texto padrão segue `TranslationServer.get_locale()`, convertido
para `en`, `pt-br` ou `de`. `pt_BR` vira `pt-br`, `de_AT` vira `de`, e qualquer
idioma que o módulo não tem cai para `en`.

| Função | Uso |
| --- | --- |
| `UTFKctHost.set_locale(code: String)` | Fixa o módulo em `en`, `pt-br` ou `de`. `""` volta a seguir o `TranslationServer` |
| `UTFKctHost.notify_locale_changed(code: String)` | Chame depois da sua própria troca de idioma. As telas abertas releem os textos |
| `UTFKctHost.get_locale() -> String` | O código que o gancho de texto padrão está lendo |
| `UTFKctHost.events.locale_changed` | O sinal que as telas abertas escutam |

## Reaproveite o carregador do módulo

Um jogo com tabelas de tradução próprias pode usar o mesmo carregador e a mesma
regra de fallback:

- `UTFKctHost.load_tables(directory: String) -> Dictionary` lê cada
  `<code>.json` de uma pasta e devolve tabelas planas com chaves em pontos,
  de código para tabela.
- `UTFKctHost.find_text(tables: Dictionary, code: String, key: String) -> Dictionary`
  procura a chave na tabela daquele código e depois em inglês. Devolve
  `{"text", "locale"}`, com `locale` igual a `""` quando nenhuma tabela tem a
  chave.
- `UTFKctHost.module_tables() -> Dictionary` devolve as tabelas do próprio
  módulo, para você juntar com as suas.

```gdscript
var tables := UTFKctHost.load_tables("res://addons/utfpr_kinect/locales")
var found := UTFKctHost.find_text(tables, "pt-br", "calibration.ready")
if found["locale"].is_empty():
	push_warning("missing text: calibration.ready")
```

Para trocar textos do módulo, junte as traduções do seu projeto por cima de
`UTFKctHost.module_tables()` e forneça callbacks para `HOOK_TEXT` e
`HOOK_HAS_TEXT`. Sem esses ganchos, o addon usa as traduções incluídas.

## Sinais das telas

Os ganchos cuidam de texto e som. A navegação passa por sinais: nenhuma tela do
módulo troca de cena. [Dwell e componentes de interface](Dwell-e-Componentes-de-Interface#telas-prontas)
lista todos os sinais.

Referência completa, em inglês:
[`docs/KINECT_INTEGRATION.md`, Give the module words, a voice, and sounds](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#give-the-module-words-a-voice-and-sounds).
