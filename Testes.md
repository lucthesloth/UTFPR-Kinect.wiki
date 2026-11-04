[English](Testing)

# Testes

O módulo tem dois tipos de teste: suítes em GDScript que rodam no Godot sem
interface (headless), e programas .NET que conferem o formato dos pacotes das
bridges. Nenhum teste precisa de sensor.

## Suítes em GDScript

As suítes em `tests/` são scripts `SceneTree`. Cada uma sai com código 0
quando passa. O addon não pode ter um `project.godot` próprio, porque o Godot
ignora uma pasta que tem um. Por isso o runner monta um projeto temporário:

1. Copia o addon para uma pasta temporária, sem `.git`, `bin` e `obj`.
2. Escreve um `project.godot` mínimo com o plugin e os dois autoloads.
3. Importa duas vezes. A primeira importação de um projeto novo já travou
   dentro do Godot ao importar uma fonte, então só a segunda precisa dar certo.
4. Roda `tests/host_setup.gd` e depois cada `tests/test_*.gd`.

O `APPDATA` aponta para dentro do projeto temporário, então os arquivos
`user://` nunca encostam nas suas configurações de verdade. Quando todas as
suítes passam, o runner apaga o projeto temporário.

### Como rodar

No Windows:

```powershell
$env:GODOT = "C:\Godot\Godot_v4.7.2-stable_win64_console.exe"
tests\run_tests.ps1
tests\run_tests.ps1 -Suite test_four_corners.gd -Keep
```

`-Godot <path>` funciona no lugar da variável `GODOT`. No Linux ou no macOS:

```bash
GODOT=/caminho/para/godot tests/run_tests.sh
GODOT=/caminho/para/godot tests/run_tests.sh --keep test_multiplayer.gd
```

Uma suíte falha com código de saída diferente de zero ou com qualquer linha
`SCRIPT ERROR` no log. `-Keep` e `--keep` mantêm o projeto temporário e os
logs. O runner sai com código 2 quando não encontra o Godot.

### As suítes

| Suíte | Cobre |
| --- | --- |
| `test_bridge_supervisor.gd` | As decisões do supervisor, com um processo falso e um relógio controlado pelo teste |
| `test_four_corners.gd` | O exemplo dos quatro cantos: ordem das fases, a mão errada, os dwells, o reinício |
| `test_hand_motion_filter.gd` | O filtro One Euro da mão com entrada ruidosa |
| `test_hand_states.gd` | Formato da mão: leitura de `hs`/`hc`, o anúncio no `hello`, o filtro contra piscadas, ponteiros de assento, o botão do mouse e o Kinect v1 |
| `test_module_screens.gd` | O plugin, as configurações e as telas sem nenhum jogo por trás |
| `test_mouse_control.gd` | A entrada pelo mouse e a troca de controle entre Kinect e mouse |
| `test_multiplayer.gd` | Entrada na lista, cruzamento, oclusão, tolerância, limite de jogadores |
| `test_multiplayer_receiver.gd` | A recepção de `mbody` e a ligação com a lista de jogadores |
| `test_player_cursors.gd` | Ids de ponteiro, o jogador principal, a porta de entrada, o modo follow, botões de menu compartilhados e a sessão do lobby |
| `test_shadow_receiver.gd` | A decodificação KSV1 de `tests/fixtures/shadow_frame.bin` |

Dois scripts ficam fora do runner:

- `test_bridge_integration.gd` confere pacotes reais do SimBridge. Abra o
  SimBridge antes e rode
  `godot --headless --path . --script res://addons/utfpr_kinect/tests/test_bridge_integration.gd`.
- `smoke_bridge_supervisor.gd` abre o SimBridge pelo supervisor, mata o
  processo com `taskkill` e confere o reinício. Só roda no Windows:
  `godot --headless --path . --script res://addons/utfpr_kinect/tests/smoke_bridge_supervisor.gd -- --bridge --bridge-variant=sim`.

Num jogo com o plugin ativado, rode qualquer suíte direto:

```bash
godot --headless --path . --script res://addons/utfpr_kinect/tests/test_four_corners.gd
```

Um script `-s` compila antes de os autoloads existirem. Nas suas suítes,
alcance o manager com `root.get_node(^"UTFKctInputManager")` e não use
`preload` num script que cita um autoload.

## Testes de pacotes das bridges

Estes precisam do .NET SDK. Eles rodam o SimBridge ou os geradores de pacote,
nunca um sensor.

```
dotnet run --project addons/utfpr_kinect/bridge/Tests/MultiBodyWire -c Release
dotnet run --project addons/utfpr_kinect/bridge/Tests/MultiBodyWire -c Release -- --capture <path to SimBridge.exe> --players 4 --seconds 12
dotnet run --project addons/utfpr_kinect/bridge/Tests/ShadowWire -c Release
```

- `MultiBodyWire` confere o gerador de `mbody` e, com `--capture`, o roteiro
  `--players` do SimBridge no tráfego UDP de verdade. Ele usa uma porta livre,
  nunca a 27015, então pode rodar junto com o jogo.
- `ShadowWire` confere a composição dos rótulos, o cabeçalho KSV1, a ida e
  volta do gzip, e que os pacotes de corpo continuam saindo enquanto o envio
  de imagens está atrasado. Depois de mudar o formato dos pacotes, gere o
  arquivo de teste de novo com
  `-- --fixture addons/utfpr_kinect/tests/fixtures/shadow_frame.bin` e faça
  commit.

O repositório não tem CI. Rode as suítes você mesmo antes de enviar.
