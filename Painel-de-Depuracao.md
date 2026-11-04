[English](Debug-Overlay)

# Painel de depuração

O `UTFKctDebugOverlay` (`ui/debug_overlay.gd`) mostra toda a cadeia de entrada
numa tela só. Quando a entrada parecer estranha, abra o painel primeiro.

## Instale o painel

A sua cena de boot instala o painel uma vez. Uma cena que você roda sozinha com
F6 também precisa instalar. Chamar de novo não causa problema:

```gdscript
UTFKctDebugOverlay.install(get_tree())
```

O painel fica na raiz da janela, então sobrevive a qualquer troca de cena.
`install()` devolve o painel como um `CanvasLayer`.

## O que ele mostra

Aperte F1 (`debug_toggle_overlay`) para abrir e fechar.

- Lado esquerdo: qual adaptador venceu, o que a fonte diz sobre si mesma, os
  metros crus, o cursor calibrado, a faixa de calibração e o progresso do
  dwell. Com o multijogador ligado, cada lugar com rótulo, cor, estado e id do
  corpo, mais uma barra de entrada para cada corpo esperando.
- Lado direito: o estado da bridge (running, starting, probing, stopping,
  stalled, crashed, external, stopped ou disabled), o PID, o tempo ligado, o
  número de reinícios, o último erro, os pacotes por segundo e as últimas dez
  linhas que a bridge imprimiu. Também mostra o socket de sombras: porta
  visual, erro de bind, total de pedaços, quadros completos e rejeitados, e a
  idade do quadro.

## Teclas

F2 (`debug_recalibrate`) funciona a qualquer momento. Ele emite
`recalibrate_requested`, e o seu jogo conecta esse sinal à tela de calibração.

As teclas abaixo funcionam com o painel aberto. O lado direito tem um botão
para cada uma.

| Tecla | Ação |
| --- | --- |
| F3 | Inicia a bridge |
| F4 | Para a bridge. Ela fica parada até você iniciar de novo |
| F5 | Reinicia a bridge |
| F6 | Liga ou desliga o reinício automático depois de uma falha ou travada |
| F7 | Alterna a variante: auto, v2, v1, sim. Reinicia uma bridge em execução |
| F8 | Alterna o tamanho da máscara antiga: 64x53, 48x40, 32x27. A imagem de sombras continua em 1280x720 |
| F9 | Liga ou desliga as linhas de estatística `--verbose` da bridge |
| F10 | Liga ou desliga a abertura junto com o jogo |
| F11 | Liga ou desliga o multijogador. Fica salvo |
| Shift+F11 | Alterna o modo de entrada: raise_hand, stand_still, either. Fica salvo |

Cada tecla só dispara com exatamente os seus modificadores, então Shift+F11
nunca liga o multijogador junto. O F12 fica livre porque o Windows reserva essa
tecla para depuradores. Cada tecla salva só o próprio ajuste no arquivo de
configuração da bridge, então um argumento de linha de comando nunca é salvo
sem querer.

## Adicione linhas suas

Registre uma seção. O callable devolve um `Dictionary` de rótulo para valor e
roda a cada atualização:

```gdscript
UTFKctDebugOverlay.add_section("SESSION", func() -> Dictionary:
	return {"best score": str(best_score)})
```

`remove_section(title)` tira a seção, e `get_section_titles()` lista as seções.

## Mais saída

Passe `-- --bridge-verbose` ou aperte F9. A bridge passa a imprimir uma linha
de estatística por segundo, e o painel mostra essa linha. O supervisor imprime
as mudanças de estado no stdout, por exemplo
`Bridge supervisor: disabled, headless run; pass --bridge to launch`. Use a
versão console do Godot para ver essas mensagens.

Referência completa, em inglês:
[`docs/KINECT_INTEGRATION.md`, Debugging](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#debugging).
