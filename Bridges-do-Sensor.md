[English](Bridges)

# Bridges do sensor

O jogo nunca carrega um SDK do Kinect. Uma bridge é um pequeno programa de
console que usa um SDK só, lê o sensor e manda as articulações para o jogo por
UDP local. Assim os runtimes do Kinect v1 e do v2 nunca precisam carregar no
mesmo processo.

| Projeto | Alvo | Precisa de |
| --- | --- | --- |
| `bridge/KinectV1Bridge/` | `net48`, x86 | Kinect for Windows SDK 1.8 |
| `bridge/KinectV2Bridge/` | `net48`, x64 | Kinect for Windows SDK 2.0 |
| `bridge/SimBridge/` | `net7.0` | nada |

As três usam o mesmo `bridge/Shared/BridgeCore.cs`, com os tipos de pacote, o
gerador de JSON, os nomes das articulações e a trava de corpo. O formato dos
pacotes não tem como divergir entre elas.

Os dois SDKs do Kinect vêm com assemblies do .NET Framework que a Microsoft
nunca portou, então o .NET Core e o .NET 5 em diante não conseguem carregá-los.
`net48` é o único alvo que funciona. A `KinectV2Bridge` é x64 porque o driver e
o serviço do v2 só existem em 64 bits.

## Formato da mão

A `KinectV2Bridge` manda o formato da mão de cada corpo, aberta, fechada ou em
laço, nos campos opcionais `hs` e `hc`, e anuncia `hand_state` no `hello`. A
`KinectV1Bridge` não manda nenhum dos dois, porque os esqueletos do SDK 1.8 não
têm formato de mão. O `InteractionStream` do Kinect for Windows Toolkit 1.8
informa quando a mão agarra e solta, e é a única fonte possível no v1; a
bridge não usa esse recurso. No v1 o jogo lê toda mão como desconhecida, então
os jogos mantêm o dwell e o deslizar como a entrada que funciona em qualquer
sensor. Veja a [API de entrada](API-de-Entrada#formato-da-mão).

## O jogo inicia a bridge

O `UTFKctInputManager` cria um supervisor de bridge
(`core/bridge_supervisor.gd`) no próprio `_ready()`. O supervisor roda em
qualquer cena, inclusive numa que você abre com F6. Ao iniciar, ele:

1. Escuta por 1,2 s. Se já chegam pacotes, adota aquela bridge e deixa ela
   rodando.
2. Se não, abre uma bridge. A variante `auto` tenta o v2 primeiro e, quando
   ele sai sem mandar nada, a próxima tentativa usa o v1.
3. Reinicia uma bridge que fecha ou fica 3 s em silêncio, esperando 1, 2, 4, 8
   e depois 15 s entre as tentativas. 20 s transmitindo sem problema zeram a
   espera.
4. Encerra a bridge quando o jogo fecha.

Numa execução sem interface (headless) o supervisor fica desligado, a menos
que você passe `--bridge`. Assim os testes nunca abrem uma bridge.

## Onde o jogo procura

Pelo editor, dentro de `addons/utfpr_kinect/bridge/`:

1. `<Name>/bin/Release/<framework>/<Name>.exe`, a sua build. `<framework>` é
   `net48` ou `net7.0`.
2. `<Name>/bin/Debug/<framework>/<Name>.exe`
3. `prebuilt/<Name>/<Name>.exe`, a build que vem no repositório
4. `<Name>/<Name>.exe`

Num jogo exportado: `bridge/<Name>/<Name>.exe` ao lado do executável, depois
`bridge/<Name>.exe`, depois `<Name>.exe` na pasta do jogo.

`exe_path` no arquivo de configuração da bridge, ou `--bridge-path=<file>`,
passa na frente de tudo isso. Um caminho informado que não existe gera erro, e
o jogo não tenta os outros.

## Bridges pré-compiladas

`bridge/prebuilt/` tem as versões Release das três, então um checkout novo
roda sem .NET SDK e sem SDK do Kinect.

| Pasta | Roda com |
| --- | --- |
| `prebuilt/SimBridge/` | Runtime do .NET 7 ou mais recente. O `RollForward` é `Major`, então .NET 8 ou 9 também serve |
| `prebuilt/KinectV2Bridge/` | .NET Framework 4.8 e o Kinect for Windows Runtime 2.0 |
| `prebuilt/KinectV1Bridge/` | .NET Framework 4.8 e o Kinect for Windows Runtime 1.8 |

O `Microsoft.Kinect.dll` fica de fora. O runtime do Kinect instala esse
arquivo no cache global de assemblies, e a licença do SDK só permite
redistribuir o instalador do runtime. Uma bridge de sensor aberta sem o runtime
imprime `Microsoft.Kinect 1.8 is not installed` (ou 2.0) e sai com código 1.

## Recompile

O `bridge/build.ps1` roda `dotnet build -c Release` para cada bridge e
substitui a pasta `prebuilt/<Name>/`. Ele precisa do .NET SDK 7.0 ou mais
recente. O `bridge/build.cmd` roda o mesmo script pelo `cmd`.

```bat
bridge\build.cmd
bridge\build.cmd -Bridge SimBridge
bridge\build.cmd -KinectSdk10Dir "C:\Program Files\Microsoft SDKs\Kinect\v1.8"
```

- `-Bridge` aceita `SimBridge`, `KinectV2Bridge`, `KinectV1Bridge`, ou mais de
  um. O padrão são as três.
- As bridges de sensor compilam contra `Assemblies\Microsoft.Kinect.dll`
  dentro de `KINECTSDK10_DIR` e `KINECTSDK20_DIR`, que os instaladores do SDK
  definem. `-KinectSdk10Dir` e `-KinectSdk20Dir` sobrescrevem essas variáveis.
- Quando falta um SDK, o script diz qual, pula aquela bridge, não mexe na
  pasta antiga em `prebuilt/` e sai com código 1.

Depois, faça commit dos arquivos novos em `prebuilt/`. Para compilar um
projeto sem mexer em `prebuilt/`:

```
dotnet build addons/utfpr_kinect/bridge/KinectV2Bridge -c Release
```

## SimBridge

O SimBridge manda um esqueleto sintético sentado pelo protocolo de verdade,
então o caminho do Kinect roda sem sensor. Abra com `-- --bridge-variant=sim`,
aperte F7 no painel de depuração até a variante mostrar `sim`, ou rode você
mesmo antes do jogo:

```
dotnet run --project addons/utfpr_kinect/bridge/SimBridge -- --motion sweep
dotnet run --project addons/utfpr_kinect/bridge/SimBridge -- --dev kinect_v1 --motion lost
dotnet run --project addons/utfpr_kinect/bridge/SimBridge -- --multi --players 4
```

| `--motion` | O que a mão faz |
| --- | --- |
| `idle` | Oscila poucos milímetros |
| `sweep` | Percorre todo o alcance em 20 s |
| `dwell` | Vai até um ponto, para 3 s e segue |
| `swipe` | Descansa, dispara em 0,3 s e volta em 4 s |
| `lost` | 4 s rastreada, depois 3 s sem rastreamento |

Outras flags: `--dev kinect_v1|kinect_v2|sim`, `--hand left|right`,
`--reach <metres>`, `--noise <metres>`, `--intruder`, `--duration <s>` e
`--players <n>`. `--grip none|cycle|open|closed` acrescenta o formato da mão
que se move: `cycle` repete, a cada 5 s, mão aberta, uma piscada fechada de
40 ms, um punho mantido e um trecho curto de confiança baixa. O SimBridge
recusa `--grip` junto com `--dev kinect_v1`. O jogo não tem adaptador para `--dev sim`, então com esse
valor ele fica no mouse. Para a lista completa, rode
`dotnet run --project addons/utfpr_kinect/bridge/SimBridge -- --help`.

## Linha de comando do jogo

Coloque estes argumentos depois de `--` na linha de comando do jogo:

| Argumento | Efeito |
| --- | --- |
| `--no-bridge` | Não abre bridge nesta execução |
| `--bridge` | Abre a bridge mesmo sem interface (headless) |
| `--bridge-variant=<auto, v2, v1, sim>` | Usa essa bridge nesta execução |
| `--bridge-path=<file>` | Usa esse executável nesta execução |
| `--bridge-verbose` | Passa `--verbose` para a bridge |
| `--bridge-players=<1..6>` | Quantos jogadores o SimBridge simula no multijogador |
| `--multiplayer`, `--no-multiplayer` | Liga ou desliga a lista de jogadores nesta execução |
| `--join-mode=<raise_hand, stand_still, either>` | Modo de entrada nesta execução |
| `--max-players=<1..6>` | Máximo de jogadores ao mesmo tempo nesta execução |
| `--cursor-mode=<follow, both_hands>` | Modo de cursor nesta execução |
| `--accept-joins` | Aceita jogadores novos sem o lobby |

O painel de depuração salva as escolhas no arquivo de configuração da bridge
(`utfpr_kinect/storage/bridge_config_path`): `autostart`, `auto_restart`,
`variant`, `mask_size`, `verbose`, `exe_path`, `extra_args` e `sim_players`
em `[bridge]`, e `enabled`, `join_mode` e `cursor_mode` em `[multiplayer]`.
Um argumento de linha de comando nunca fica salvo.

## O que já foi verificado

O SimBridge foi compilado, executado e conferido pacote a pacote. As duas
bridges de sensor compilam em Release com os SDKs instalados. Nenhum Kinect v1
ou v2 conectado foi usado ainda para verificar a transmissão ao vivo, a
qualidade do rastreamento, o modo `--multi` ou se um punho de verdade é lido
como fechado com confiabilidade. O mapeamento do formato da mão no v2 ainda
não foi compilado. O
[`bridge/README.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/bridge/README.md#what-is-verified-and-what-is-not),
em inglês, lista as verificações de hardware pendentes.
