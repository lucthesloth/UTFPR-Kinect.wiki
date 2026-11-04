[English](Troubleshooting)

# Solução de problemas

Comece pelo [painel de depuração](Painel-de-Depuracao): aperte F1 e leia o
estado da bridge e as últimas linhas que ela imprimiu. A maioria dos problemas
aparece ali.

## O projeto não carrega os autoloads

A pasta `addons/utfpr_kinect/` está vazia. Um clone normal não baixa os
submódulos. Rode `git submodule update --init`, ou clone com
`--recurse-submodules`. Se você copiou a pasta, confira se o caminho é
exatamente `addons/utfpr_kinect/`.

## O jogo fica no mouse mesmo com o sensor conectado

Abra o painel com F1.

- Estado `crashed`: leia o último erro e as linhas do log. "no v2 bridge
  executable" significa que o jogo não achou nenhuma bridge. Confira se
  `bridge/prebuilt/` está lá, ou compile a bridge em Release.
- Estado `disabled`: procure `--no-bridge`, `autostart` falso no arquivo de
  configuração da bridge, uma execução headless, ou outro programa ocupando a
  porta UDP (`utfpr_kinect/bridge/udp_port`, 27015 por padrão).
- Uma linha `Microsoft.Kinect 1.8 is not installed` (ou 2.0) no log: instale o
  Kinect for Windows Runtime do seu sensor. O addon não traz o
  `Microsoft.Kinect.dll`.

## A bridge roda, mas nenhum jogador é rastreado

- Confira a distância. O Kinect v1 precisa de uns 0,8 m, ou 0,4 m no modo
  near, e o Kinect v2 de uns 0,5 m.
- Confira se só um SDK ou runtime do Kinect está instalado. Com os dois, o
  sensor pode se ligar ao driver errado. O Gerenciador de Dispositivos mostra o
  sensor funcionando enquanto o SDK diz que não há nada conectado.
- No Kinect v2, confirme a porta USB 3.0 e o serviço KinectMonitor.

## O SimBridge roda, mas nada se mexe

Uma bridge aberta com `--dev sim` não corresponde a nenhum adaptador. Use o
padrão `kinect_v2` ou `--dev kinect_v1`. Uma bridge que você abriu por conta
própria aparece como `external` no painel. O SimBridge pré-compilado também
precisa do runtime do .NET 7 ou mais recente.

## A mão some e volta em `is_hand_tracked()`

O sensor está inferindo a mão, normalmente porque ela está atrás do corpo ou
fora do campo de visão. Deixe os alvos dentro do alcance calibrado do jogador
e trate uma mão ausente como "não está aqui agora", não como erro.

## O cursor cobre só parte da tela, ou passa do ponto

O perfil não corresponde a esse jogador. Aperte F2 para calibrar de novo. Se
você roda a cena sozinha, confira se ela chama
`UTFKctAccessibilityManager.load_profile()`.

## Esquerda e direita parecem trocadas

Não inverta o x. `UTFKctHandCursor.to_screen()` desenha uma imagem espelhada,
que é o que um jogador de frente para a tela espera.

## A imagem de sombras está sempre vazia

`get_shadow_frame()` devolve `{}` com o mouse e com o SimBridge. Com um sensor,
confira no painel a porta visual, os erros de bind e a contagem de quadros. Uma
bridge compilada antes da imagem composta só manda a máscara de silhueta
antiga.

## O F1 não faz nada

A cena foi aberta sozinha e não chamou
`UTFKctDebugOverlay.install(get_tree())`. Se o seu projeto já tinha uma ação
`debug_toggle_overlay`, o plugin manteve a sua tecla.

## Nada acontece quando a calibração termina ou o lobby fecha

As telas do módulo nunca trocam de cena. Conecte `finished` no
`UTFKctCalibrationUI` ou `closed` no `UTFKctPlayLobby`. A tela registra um
aviso com o nome do sinal que falta conectar.

## Cliques do mouse chegam à minha cena enquanto o Kinect está no controle

O `_input` roda na ordem inversa da árvore, então a sua cena vê o evento antes
de o `UTFKctInputManager` descartar. Confira
`UTFKctInputManager.is_mouse_ignored()` no seu `_input`.

## O multijogador fica com um corpo só

Uma bridge compilada antes do multijogador sai com código 2 ao receber
`--multi`. O supervisor tenta de novo uma vez sem a flag e mantém essa bridge
com um corpo durante a sessão, e o painel avisa. Recompile a bridge, ou use a
pré-compilada atual.

## O jogo exportado não acha a bridge

O Godot não exporta `bridge/`. Copie cada pasta `bridge/prebuilt/<Name>/` para
`bridge/<Name>/` ao lado do executável do jogo. Veja
[Bridges do sensor](Bridges-do-Sensor#onde-o-jogo-procura).

Referência completa, em inglês:
[`docs/KINECT_INTEGRATION.md`, Troubleshooting](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#troubleshooting).
