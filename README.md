# Grid Battler — PvP

Protótipo de jogo tático em grid (inspirado em Mega Man Battle Network), vertical para celular, com PvP direto entre dois aparelhos.

## Como jogar com alguém

1. Os dois abrem o link do jogo (GitHub Pages).
2. Um toca em **PvP · salas → criar sala**. Quem cria é o **host**: a partida roda no aparelho dele e as regras (⚙) são as dele.
3. O outro toca em **PvP · salas** e, quando a sala aparecer na lista, em **entrar**.
4. Cada um usa o próprio baralho e o próprio modo de controle do tiro básico.

A conexão é direta entre os aparelhos (WebRTC). O serviço gratuito do PeerJS só é usado para os dois se encontrarem. O ping aparece no canto superior: verde até 30ms.

## Resultados

Toda partida (vs bot ou PvP) fica salva no navegador. No menu, **copiar resultados** copia tudo em JSON para colar na conversa e analisar.

## Arquivos

- `index.html`: o jogo inteiro (um arquivo só).

## Teste local da rede

Com um servidor PeerJS próprio, abra `index.html?ps=HOST:PORTA/caminho` (por exemplo `?ps=127.0.0.1:9000/peerjs`).

## Celular: gesto de voltar e tela cheia

O gesto de voltar do Android é do sistema e nenhuma página consegue desligá-lo. O jogo se protege assim:
- durante a partida, o gesto de voltar é absorvido (aparece um aviso; para sair, use **‹ menu**);
- ao começar uma partida no celular, o jogo entra em tela cheia (no Android, o primeiro "voltar" só sai da tela cheia);
- melhor opção: **instalar como app** (menu do Chrome → "Adicionar à tela inicial" / "Instalar app"). Ele abre em tela cheia, sem barra do navegador.
