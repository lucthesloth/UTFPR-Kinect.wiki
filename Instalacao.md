[English](Installation)

# Instalação

O addon precisa ficar em `res://addons/utfpr_kinect/`. As cenas, os autoloads e
os valores padrão usam esse caminho, então uma cópia em outro lugar não
carrega.

## Pegue os arquivos

Escolha um dos dois jeitos.

### Copiando a pasta

1. Baixe o repositório em https://github.com/lucthesloth/utfpr_kinect.
2. Coloque o conteúdo em `addons/utfpr_kinect/` dentro do seu projeto Godot.

### Como submódulo do git

Na raiz do seu projeto:

```bash
git submodule add https://github.com/lucthesloth/utfpr_kinect.git addons/utfpr_kinect
git submodule update --init
```

Quem clonar o seu jogo vai precisar de `git clone --recurse-submodules`, ou de
`git submodule update --init` depois de um clone normal. Sem isso,
`addons/utfpr_kinect/` fica vazia e o projeto não consegue carregar os
autoloads.

## Ative o plugin

Abra **Projeto > Configurações do Projeto > Plugins** e ative o
**UTFPR Kinect**. Ao ativar, o plugin muda três coisas e salva o
`project.godot`:

- Adiciona os autoloads `UTFKctAccessibilityManager` e `UTFKctInputManager`,
  nessa ordem. O input manager lê o perfil no próprio `_ready()`, então o
  accessibility manager precisa carregar antes. Se o seu projeto listar o
  input manager primeiro, o plugin troca a ordem.
- Adiciona cinco ações de entrada. Se o seu projeto já tiver uma delas, as
  suas teclas continuam valendo.
- Registra as configurações de projeto `utfpr_kinect/` com os valores padrão.

| Ação | Teclas |
| --- | --- |
| `debug_swipe_left` | A, seta para a esquerda |
| `debug_swipe_right` | D, seta para a direita |
| `debug_toggle_overlay` | F1 |
| `debug_recalibrate` | F2 |
| `calibration_skip` | Espaço, Enter |

Desativar o plugin remove os dois autoloads, se eles ainda apontam para o
addon. As ações de entrada e as configurações continuam no projeto.

## Configurações do projeto

Todas ficam em `utfpr_kinect/` nas Configurações do Projeto. Um projeto que
nunca ativou o plugin recebe esses mesmos padrões.

| Configuração | Padrão | O que controla |
| --- | --- | --- |
| `storage/profile_path` | `user://utfpr_kinect/profile.cfg` | Onde o perfil de conforto é salvo |
| `storage/bridge_config_path` | `user://utfpr_kinect/bridge.cfg` | Onde ficam os ajustes da bridge e do multijogador |
| `bridge/editor_root` | `addons/utfpr_kinect/bridge` | A pasta das bridges quando você roda pelo editor |
| `bridge/export_subfolder` | `bridge` | A pasta das bridges ao lado do executável exportado |
| `bridge/udp_port` | `27015` | A porta local em que o jogo escuta |
| `bridge/visual_port` | `0` | A porta da imagem de sombras. Zero usa a porta do corpo mais um, normalmente 27016 |
| `bridge/autostart` | `true` | Se uma bridge é iniciada junto com o jogo |
| `bridge/default_variant` | `auto` | `auto`, `v2`, `v1` ou `sim` |
| `multiplayer/max_players` | `6` | Lugares na lista de jogadores, de 1 a 6 |
| `multiplayer/join_mode` | `raise_hand` | `raise_hand`, `stand_still` ou `either` |
| `multiplayer/cursor_mode` | `follow` | `follow` ou `both_hands` |
| `ui/theme` | `res://addons/utfpr_kinect/ui/theme/utfpr_kinect_theme.tres` | O tema das telas do módulo. Vazio significa nenhum |

Depois que o arquivo de configuração da bridge guarda um valor, ele passa na
frente de `bridge/autostart`, `bridge/default_variant`,
`multiplayer/join_mode` e `multiplayer/cursor_mode`.

## Exporte o jogo

O Godot não exporta `bridge/`, porque a pasta tem um `.gdignore`. Depois de
exportar:

1. Copie cada pasta `addons/utfpr_kinect/bridge/prebuilt/<Name>/` para
   `bridge/<Name>/` ao lado do executável do jogo.
2. Inclua `addons/utfpr_kinect/tests/*` no filtro de exclusão do preset de
   exportação, para os testes não irem junto.

A ordem de busca completa está em [Bridges do sensor](Bridges-do-Sensor).

## Próximo passo

Monte a sua primeira cena no [Início rápido](Inicio-Rapido).
