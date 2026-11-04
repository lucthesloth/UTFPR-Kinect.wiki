[English](Calibration-and-Accessibility-Profile)

# Calibração e perfil de acessibilidade

Cada jogador tem um alcance diferente. A calibração mede esse alcance, e o
perfil de acessibilidade guarda o resultado junto com os ajustes de conforto do
jogador. Quem alcança 10 cm e quem alcança 80 cm cobrem a tela inteira do
mesmo jeito.

## O perfil

`UTFKctAccessibilityProfile` (`core/accessibility_profile.gd`) é um
`Resource`. Os limites de alcance ficam em metros a partir do centro dos
ombros.

| Campo | Padrão | Significado |
| --- | --- | --- |
| `left_limit` | -0,35 | Borda esquerda do alcance |
| `right_limit` | 0,35 | Borda direita |
| `down_limit` | -0,30 | Borda de baixo |
| `up_limit` | 0,25 | Borda de cima |
| `dwell_duration` | 1,4 | Segundos com a mão parada para apertar um alvo |
| `input_smoothing` | 0,25 | Força do filtro. O padrão do aparelho vale até o jogador escolher um nível |
| `smoothing_chosen` | false | Verdadeiro depois que o jogador escolheu a suavização |
| `swipe_threshold` | 0,32 | Quanto o gesto de deslizar precisa andar |
| `swipe_max_duration` | 1,2 | Duração máxima do gesto, em segundos |
| `dead_zone` | 0,02 | Zona morta do `UTFKctMovementDetector`, que nenhuma tela do módulo usa ainda |
| `movement_sensitivity` | 1,0 | Ganho do `UTFKctMovementDetector` |
| `seated_mode` | true | O jogador está sentado |
| `reduced_motion` | false | Menos efeitos em movimento, por exemplo nos botões de dwell |

`normalize_joint(state, id) -> Vector2` transforma uma articulação numa
posição de 0 a 1 usando os limites desse perfil.

## Carregar e salvar

O `UTFKctAccessibilityManager` (`core/accessibility_manager.gd`) é um autoload
que guarda o perfil ativo.

| Método ou sinal | Significado |
| --- | --- |
| `load_profile() -> UTFKctAccessibilityProfile` | Lê `utfpr_kinect/storage/profile_path` e torna esse perfil o ativo |
| `save_profile(profile: UTFKctAccessibilityProfile = null)` | Grava o perfil ativo, ou o que você passar |
| `has_saved_profile() -> bool` | Separa a primeira execução das seguintes |
| `last_load_used_defaults() -> bool` | Verdadeiro quando a última leitura não achou arquivo |
| `get_profile()`, `set_profile(profile)` | O perfil ativo |
| `get_dwell_duration()`, `get_swipe_threshold()`, `get_smoothing()`, `get_dead_zone()`, `is_seated_mode()`, `is_reduced_motion()` | Valores individuais do perfil ativo |
| `signal profile_changed(profile)` | O perfil ativo mudou |
| `signal calibration_completed(profile)` | Uma calibração terminou |

Ao salvar, o módulo mantém as chaves que ele não lê, então o seu jogo pode
guardar os próprios ajustes no mesmo arquivo. As chaves antigas
`preferred_hand`, `auto_hand` e `timers_enabled` somem no próximo salvamento.

Enquanto não existir arquivo em `storage/profile_path`, o módulo lê
`user://profile.cfg`, onde as versões anteriores à separação do módulo
salvavam o perfil. O próximo salvamento grava no caminho novo e não mexe no
arquivo antigo.

Uma cena que você roda sozinha pula a sua cena de boot, então carregue o perfil
você mesmo:

```gdscript
UTFKctAccessibilityManager.load_profile()
```

## A tela de calibração

`ui/calibration.tscn` (`UTFKctCalibrationUI`) tem quatro etapas:

1. Levar a mão esquerda para a esquerda.
2. Levar a mão direita para a direita.
3. Levantar as duas mãos até onde for confortável.
4. Abaixar as duas mãos até onde for confortável.

Só contam amostras `TRACKED`, então uma mão piscando não grava uma borda
errada. Para cima e para baixo vale a mão que foi mais longe. Se a mão pedida
some por 3 s, a outra mão assume e o texto deixa de citar qual mão usar. Um
jogador com um braço só consegue terminar.

Espaço ou Enter (`calibration_skip`) pula a calibração e salva os valores
padrão. No fim, a tela salva o perfil e emite `finished(skipped: bool)`. Ela
nunca troca de cena. O seu jogo conecta o sinal e decide para onde ir:

```gdscript
const CALIBRATION := preload("res://addons/utfpr_kinect/ui/calibration.tscn")

func open_calibration() -> void:
	var screen := CALIBRATION.instantiate()
	screen.finished.connect(func(_skipped: bool) -> void:
		screen.queue_free())
	add_child(screen)
```

O F2 do [painel de depuração](Painel-de-Depuracao) emite
`recalibrate_requested`. Conecte esse sinal à sua tela de calibração.

As duas mãos usam a mesma faixa calibrada, medida a partir do centro dos
ombros. Para chegar à borda direita, a mão esquerda precisa cruzar o corpo. Se
um jogador com pouco alcance precisa tocar um alvo com qualquer uma das mãos,
afaste o alvo das bordas. O exemplo dos quatro cantos deixa os alvos a 0,1 de
cada borda.

## O que o jogador pode mudar

A tela "Ajustes de entrada" (`ui/accessibility_ui.tscn`) grava no mesmo perfil.
A primeira página, "Movimento e seleção", tem estes botões:

| Botão | Opções |
| --- | --- |
| Tempo para selecionar | Rápido 0,8 s, Padrão 1,4 s, Devagar 2,0 s, Mais devagar 2,6 s |
| Distância do movimento | Movimento pequeno, Padrão, Movimento grande |
| Posição | Sentado, Em pé |
| Estabilizar a mão | Desligado, Leve, Médio, Forte |
| Calibrar movimentos | Emite `calibration_requested`. Fica escondido quando `allow_calibration` é falso |
| Ponteiros em grupo | Um por jogador, Duas mãos. Só aparece com o multijogador ligado |

A segunda página, "Mais ajustes", tem "Tela mais calma" e "Restaurar padrões".
Veja [Dwell e componentes de interface](Dwell-e-Componentes-de-Interface) para
adicionar os seus próprios botões.

Referência completa, em inglês:
[`docs/KINECT_INTEGRATION.md`, Calibration](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#calibration).
