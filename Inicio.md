[English](Home)

# UTFPR Kinect

O UTFPR Kinect é um addon para Godot 4.7 que transforma um Kinect v1 ou v2 em
entrada corporal acessível. Um processo bridge lê o sensor, e o addon
transforma cada mão num cursor de 0 a 1 ajustado ao alcance calibrado do
jogador. Sem sensor, mouse e teclado assumem, então toda cena também roda num
notebook.

A cena incluída em `examples/four_corners/` demonstra entrada pelas mãos,
calibração e perda de rastreamento sem depender de outro projeto de jogo.

## Comece por aqui

1. [Instalação](Instalacao): copie a pasta ou adicione um submódulo, depois
   ative o plugin.
2. [Início rápido](Inicio-Rapido): monte uma cena que segue as duas mãos e
   aperta um botão por dwell.
3. [API de entrada](API-de-Entrada): todas as chamadas e sinais do
   `UTFKctInputManager`.

## Guias

- [Calibração e perfil de acessibilidade](Calibracao-e-Perfil-de-Acessibilidade)
- [Dwell e componentes de interface](Dwell-e-Componentes-de-Interface)
- [Ganchos do host](Ganchos-do-Host): textos, narração, sons e sinais das telas
- [Multijogador](Multijogador)
- [Mouse e teclado](Mouse-e-Teclado)
- [Painel de depuração](Painel-de-Depuracao)

## Por dentro

- [Bridges do sensor](Bridges-do-Sensor): os três processos bridge,
  pré-compilados e recompilados
- [Protocolo](Protocolo): os pacotes UDP entre a bridge e o jogo
- [Testes](Testes)
- [Solução de problemas](Solucao-de-Problemas)

## Referência completa

Estas páginas são um guia. A referência completa, em inglês, fica no
repositório:

- [`docs/KINECT_INTEGRATION.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md)
- [`docs/MULTIPLAYER.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/MULTIPLAYER.md)
- [`docs/PROTOCOL.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/PROTOCOL.md)
- [`bridge/README.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/bridge/README.md)
