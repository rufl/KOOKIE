# Executando e empacotando o KOOKIE

[English](../../docs/RUNNING_AND_PACKAGING.md)

Esta página mantém os detalhes de build, pacote e qualificação fora da página
inicial do projeto. O KOOKIE é experimental: estes comandos exercitam contratos
de evidência limitados, não uma promessa de suporte de produção.

## Execução de fonte/desenvolvimento

Instale o release oficial [Kof 1.0.0-RC-3](https://github.com/KofLang/Kof4j), tag
`kof-1.0.0-RC-3-linux-x86_64`, no commit
`a97b9ae77808e42e0a6949e4ab9ffcd794b99604`. O SHA-256 do archive Linux é
`3c6687438f2d9bebe24defee9f9250f9c8487d9194df4880057b274c5bce9692`.
O build de release executa `scripts/prepare_kof_source.sh` antes do Maven;
verifica a guarda de GC native upstream e normaliza os metadados do compilador.

Para atualizar este ambiente a partir do head atual da lab do Kof, execute
`bash scripts/install_kof_lab.sh`. Ele constrói o commit atual da lab, verifica
que a branch não avançou durante o build, depois atualiza o pin de fonte
rastreado, instala o resultado em `~/.local/share/kof4j/` e aponta atomicamente
`~/.local/bin/kof` para a nova instalação. As instalações anteriores continuam
disponíveis para rollback. Se a `lab` avançar durante o build, o instalador
falha fechado sem trocar o `kof`; execute-o novamente.

Antes de qualquer comando Kof native, execute `source scripts/kof_pin.sh`. O
script de pin coloca `scripts/kof-as/as` no início do `PATH`, então os gates
nativos exigem `clang`; o wrapper delega invocações de assembler que não são
do Kof ao assembler do sistema. Builds de apresentação SDL também exigem
`pkg-config`, FreeType 2 e HarfBuzz.

```bash
source scripts/kof_pin.sh
kof run src/main.kf --target native
```

Este comando é um caminho de qualificação em console. Ele não inicia o jogo
interativo empacotado. O próprio `kof run` não exige Python 3; Python é usado
atualmente pelo lint do repositório, validação de pacote/procedência,
validação de evidências e tooling de rendezvous.

## Cliente de jogo no navegador (não WASM)

O CLI Kof 1.0.0-RC-3 anuncia `wasm` e `wasi` para build/check; o comando `run` não
executa esses alvos. O KOOKIE não distribui gameplay em build Kof/WASM: o
entrypoint completo de `src` depende de SDL/GPU nativos e de APIs de filesystem,
enquanto `apps/web_alpha` é um cliente HTML/WebGL2 independente:

```bash
bash scripts/build_web_alpha.sh
```

A saída padrão é o site LichForge irmão em
`../../LICHFORGEWEB/assets/kookie-alpha`. Use `--output DIR` para preparar os
arquivos em outro local. Sirva-os por HTTP/HTTPS e abra a página. Ela mantém
uma única superfície de jogo: cena 3D, HUD compacto, analógicos de movimento e
olhar, botões de pulo/tiro/ataque/saco; teclado e mouse também continuam
disponíveis. O movimento começa ao tocar o analógico e depois acompanha sua
inclinação e a velocidade configurada. Configurações persiste os controles de
velocidade e sensibilidade do mouse, além de servidor, token, reconexão e
diagnósticos.

O cliente envia mensagens WebSocket limitadas de hello/ack/heartbeat, solicita
a cena autoritativa, desenha snapshots e envia ações de teclado, ponteiro e
toque. O renderer WebGL2 desenha o jogador, até oito jogadores/dummies, vida,
VFX, projéteis e objetos arremessáveis sem dependência de Three.js. WebGL2 é
obrigatório; o cliente falha fechado quando indisponível.
O conteúdo do protótipo inclui o modelo de caneca enviado para o power-up de
velocidade Coffee, ID 1. O arquivo enviado não contém licença; FBX, textura e
GLB ficam restritos ao protótipo até a confirmação dos direitos.
O conteúdo também inclui o modelo CC0 WizardHat de Devil's Work.shop para o
power-up Wizard Hat, ID 9. O renderer carrega o GLB somente para esse pickup;
autoria e procedência do archive constam no manifesto de assets.
Todos os power-ups usam um balanço vertical curto, rotação contínua, halo
pulsante no piso e dois brilhos orbitando. O efeito vale para os modelos
importados e para os meshes fallback.



Execute o caminho canônico local da cena completa pelo servidor native do Kof.
Faça o build uma vez:

```bash
server_dir="$(mktemp -d -t kookie-web-server-XXXXXX)"
bash scripts/build_web_server.sh --output "$server_dir"
```

Inicie o servidor em outro terminal a partir do diretório do pacote; o
executável carrega `lib/libkookie_web_server.so` relativo ao diretório atual:

```bash
cd "$server_dir"
KOOKIE_WEB_PORT=8766 KOOKIE_WEB_MAX_CONNECTIONS=0 ./kookie-web-server
```

Faça o build e sirva o pacote do navegador em outro terminal:

```bash
browser_dir="$(mktemp -d -t kookie-web-alpha-XXXXXX)"
bash scripts/build_web_alpha.sh --output "$browser_dir"
python3 -m http.server 8080 --directory "$browser_dir"
```

Abra
`http://127.0.0.1:8080/?kookie_ws=ws://127.0.0.1:8766/session`, clique em
`CONNECT` e use `PING`, `PROTOCOL ECHO` ou uma ação autoritativa
(`WASD`/setas para mover, `Q`/`E` para olhar, `ESPAÇO` para pular, `F` para
atirar, `M` corpo a corpo e `X` especial). Não há controle de reset no cliente;
reinícios de partida são gerenciados pelo servidor. Clique no canvas para
capturar pointer lock e usar o mouse. A admissão pede o snapshot de cena
autoritativo completo antes de habilitar os controles de ação. O servidor Kof
mantém tick, posição/câmera 3D, stamina, munição, combate, saúde e estado
autoritativo de até oito jogadores e quatro espectadores. O cliente WebGL2
carrega os GLBs staged de ganso, gato, chão e parede, exibe HUD acessível e
minimapa superior, persiste configurações limitadas e reconecta até cinco vezes
quando habilitado. WebGL2 é obrigatório para a cena 3D; o cliente falha fechado
quando não está disponível.

Mortes e quedas em partidas por equipe usam uma onda de respawn autoritativa
compartilhada: dois segundos por jogador conectado, limitados a seis segundos
(60 ticks de simulação por segundo). Jogadores eliminados voltam juntos com a
vida completa, mantendo ID, espécie e equipe. A escolha de spawn prioriza locais
a pelo menos 32 unidades do mundo dos jogadores vivos e, caso não existam,
escolhe o local mais seguro do lado da equipe. Jogadores mortos permanecem no
elenco, mas não podem mover-se nem agir. O navegador desativa os controles e
mostra a contagem do servidor; bots usam o mesmo ciclo. É uma adaptação do
modelo de onda de respawn por equipe escalada por jogadores e limitada do
OpenSoldat; tempo e posições são específicos do KOOKIE.

### Chat multiplayer e administração remota

#### Chat dos jogadores

Depois de entrar e receber a cena autoritativa, abra **LOBBY CHAT**. Selecione
**Global**, **Team** ou **Whisper**, escreva a mensagem e clique em **Send**.
O limite é de 1–80 caracteres ASCII imprimíveis. O servidor aceita no máximo
uma mensagem por jogador a cada seis ticks de simulação (300 ms a 20 Hz). As
mensagens mostram o canal e o ID numérico da sessão; IDs são temporários e não
representam contas verificadas nem apelidos autenticados.

- **Global** entrega a mensagem a todos os jogadores e espectadores conectados.
- **Team** entrega a jogadores do time Red ou Blue selecionado na entrada.
  Jogadores em free-for-all e espectadores não podem enviar mensagens de time.
- **Whisper** entrega a mensagem somente ao remetente e ao jogador ativo
  selecionado. A lista vem do snapshot autoritativo; não é possível sussurrar
  para si mesmo. Espectadores não podem enviar nem receber sussurros.

O servidor mantém em memória as 32 mensagens mais recentes e reproduz apenas as
visíveis ao destinatário que acabou de entrar. O histórico não é persistente; a
filtragem por time/destinatário é autoritativa no servidor. Não há identidade de
conta, edição ou bloqueio de mensagens nem sistema de moderação separado;
administradores podem remover jogadores com `/kick`.

#### Configuração e comandos RCON

O servidor Kof habilita `/admin` somente quando `KOOKIE_RCON_SECRET` contém
32–128 caracteres de `[A-Za-z0-9._~-]`. Gere e armazene o segredo em um gerenciador
de segredos. Nunca o registre no repositório, URL ou log. No navegador, selecione
**Remote administrator**, informe o segredo e conecte. O cliente administrador
abre `/admin` e oferece os subprotocolos WebSocket `kookie.v1` e `rcon.<segredo>`.

Digite os comandos no console do jogo; `/help` os lista:

| Comando | Efeito |
|---|---|
| `/status` | Informa tick autoritativo, quantidade de jogadores e espectadores conectados. |
| `/say <texto>` | Anuncia a mensagem a jogadores e espectadores; exige 1–80 caracteres ASCII imprimíveis. |
| `/team <id-jogador> <free|red|blue>` | Define o time do jogador ativo: free-for-all, Red (`red`) ou Blue (`blue`). Exemplo: `/team 7 blue`. |
| `/kick <id-jogador>` | Remove o jogador ativo com esse ID numérico de sessão. Exemplo: `/kick 7`. |
| `/mapvote start` | Inicia o intervalo de votação durante uma partida que não seja training. Os jogadores votam em **NEXT MATCH**. |

Os comandos não diferenciam maiúsculas de minúsculas. `/kick` e `/team` exigem
um ID numérico positivo. Sintaxe inválida retorna erro de comando; ID inexistente
retorna erro de jogador não encontrado. `/mapvote start` falha se não for
possível iniciar o intervalo (por exemplo, se já estiver ocorrendo ou se a
sessão for training).

`/admin` responde HTTP `401` se o segredo estiver ausente, malformado ou
incorreto. O listener aceita apenas loopback; o backend não termina TLS. Para
acesso remoto, coloque um proxy reverso TLS/WSS com autenticação própria diante
do listener e encaminhe somente `/admin`. Nunca envie o segredo por `ws://` em
rede não confiável: ele segue no subprotocolo WebSocket, fora da proteção do
protocolo de jogo. O RCON usa um único segredo compartilhado; não tem funções
por operador, limitação de tentativas nem log de auditoria. Restrinja o proxy e
troque o segredo se houver exposição.

A rota normal `/session` continua sem autenticação e não verifica o token
opcional do navegador. O RCON protege apenas `/admin`. Comandos do lobby em
processo, como `addbot` e `delbot`, são separados e não estão disponíveis via
RCON WebSocket. O intervalo entre partidas dura 15 segundos; sem início
administrativo, começa após 120 segundos de jogo ativo. Os mapas disponíveis
são G1 Central Pool e G2 Ruins; empate mantém o mapa atual. Cada transição
reposiciona os jogadores e reinicia o estado da partida.

### `DedicatedLobbyServer` em processo

`src/session/lobby_server.kf` define um modelo de lobby em Kof para ser
instanciado e controlado por uma aplicação host. **Não** é um processo
independente, listener de rede, lobby de navegador nem backend WebSocket. O
servidor web atual não usa esse objeto: admissão, chat, RCON e estado de jogo
WebSocket são separados. A classe não possui renderer nem transporte de
clientes; a aplicação chamadora fornece admissão, entrada, agenda de ticks,
apresentação e persistência. `room` é somente um identificador inteiro nesse
modelo, não uma sala/endpoint de rede.

Ciclo de vida típico:

1. Crie `DedicatedLobbyServer()`.
2. Inicie com `start(roomId, ownerName, trustedIdentity)` para vincular o host
   a uma identidade estável fornecida pelo chamador, ou com
   `startRoom(roomId, ownerName)` sem identidade. Consulte `ownerId()` para obter
   o ID do host.
3. Admita jogadores com `joinPlayer(identity, name)` e espectadores somente
   leitura com `joinSpectator(identity, name)`.
4. Chame `advanceTick()` no loop de ticks fixos do host; use `movePlayer`,
   `performMinigameAction`, as APIs de time/chat e os getters do roster,
   pontuação e chat.
5. Chame `stop()` para fechar a sala. `leavePlayer(ownerId)` transfere a
   propriedade ao primeiro jogador humano restante; sem humanos, encerra a sala.

| Capacidade / validação | Limite |
|---|---|
| Slots de jogadores ativos | 8 no total, incluindo owner e bots |
| Slots de espectadores somente leitura | 4 adicionais; não contam como jogadores |
| Nomes de jogador/espectador | 1–16 letras ASCII, dígitos, `_` ou `-`; únicos ignorando maiúsculas/minúsculas em ambos os rosters |
| Identidade estável | 1–64 letras ASCII, dígitos, `_`, `-` ou `:`; fornecida por chamador confiável, não autenticada pela classe |
| Vínculos identidade→nome lembrados | 256 por objeto; sobrevivem a `stop()`/`start()` no mesmo objeto, não ao reinício do processo |
| Ring de chat | 32 mensagens, 1–80 caracteres ASCII imprimíveis; sem persistência |
| ID da sala | Inteiro de 0 a 1.000.000 |
| Tick de simulação do lobby | `advanceTick()` incrementa até o limite fixo de 10.000.000 |

Os limites também ficam disponíveis por
`lobbyServerMaximumPlayers()`, `lobbyServerMaximumSpectators()`,
`lobbyServerMaximumChatMessages()`, `lobbyServerMaximumPlayerNameLength()` e
`lobbyServerMaximumChatLength()`. `start`, `startRoom` e as operações de saída
retornam `Bool`; `joinPlayer`, `joinSpectator` e `addBot` direto retornam ID
positivo do participante em caso de sucesso ou `0` em caso de falha.
`removeBotSlot` direto retorna `Bool`.

`startRoom` cria o owner sem identidade estável. O apelido desse owner não fica
vinculado a uma identidade; somente `start(room, nome, identidade)` faz esse
vínculo.

A admissão com identidade rejeita identidade ativa duplicada, nome duplicado
ignorando caixa, nome/ID malformado e identidade estável tentando reivindicar
outro apelido já registrado. A mesma identidade pode voltar após sair ou
reiniciar a sala, mantendo o apelido registrado. IDs de jogador são inteiros
positivos gerados para jogadores e espectadores; não são contas e não reiniciam
ao reiniciar a sala no mesmo objeto. Um objeto/processo novo não restaura o
registro.

Espectadores ficam em roster/getters separados e não podem mover, conversar,
agir em minijogos, sair por `leavePlayer` nem emitir comandos de owner. Contam
no limite independente de quatro espectadores, não no limite de oito
jogadores. Bots ocupam slots normais de jogador e contam no limite de oito.

Getters somente leitura do roster/status: `running`, `room`, `ownerId`,
`playerCount`, `botCount`, `gameMode`, `tick`, `spectatorCount`,
`maximumSpectators` e `lastCommandResult`. Getters de jogadores:
`playerIdAt`, `playerNameAt`, `playerIdentityAt`, `playerTeamAt`,
`playerScoreAt`, `playerXAt`, `playerZAt` e `playerIsBotAt`; os índices de slot
são base zero. Getters de espectadores: `spectatorIdAt`, `spectatorNameAt`,
`spectatorIdentityAt` e `spectatorIdActive`. O estado continua em memória e é
possuído pela instância.

#### Propriedade e comandos de bot

Somente o owner pode chamar `addBot`, `removeBotSlot`, `setPlayerTeam` e
`executeAdminCommand`. Se ele sair, a propriedade passa ao primeiro
participante não bot restante. O parser em processo aceita comandos em
minúsculas (sem `/`), com até 96 caracteres:

| Comando | Resultado |
|---|---|
| `addbot NOME` | Adiciona um bot sem time. |
| `addbot NOME red` / `blue` / `yellow` / `green` | Adiciona um bot no time 1 / 2 / 3 / 4. O time deve estar em minúsculas; nome segue a regra de 1–16 caracteres. |
| `delbot SLOT` | Remove o bot do slot 1–8, numerado a partir de 1; `SLOT` **não** é ID de jogador. |

Times: `0` free-for-all, `1` red, `2` blue, `3` yellow, `4` green.
`setPlayerTeam(ownerId, slotUmBased, team)` altera um slot ocupado. Getters do
roster como `playerNameAt` e `playerTeamAt` usam índices de slot começando em
zero. O owner também pode usar as APIs diretas de bot; elas repetem a
verificação de owner. `leavePlayer` não remove bots; use `delbot` ou
`removeBotSlot`.

`executeAdminCommand` retorna `lobbyServerCommandOk()` (0), `Offline` (1),
`PermissionDenied` (2), `Invalid` (3), `Full` (4) ou `NotBot` (5). `addbot`
retorna `Full` ao atingir a capacidade; nome/time inválido retorna `Invalid`.
`delbot` com slot válido vazio ou ocupado por humano retorna `NotBot`. Essa
verificação de owner em processo **não é autenticação RCON**; esses comandos não
estão disponíveis em `/admin` via WebSocket.

#### Modos de jogo e ticks autoritativos

`setGameMode(mode)` aceita `lobbyServerGameFreeRoam()` (0),
`lobbyServerGameRace()` (1), `lobbyServerGameTargetPractice()` (2) e
`lobbyServerGameTag()` (3). Trocar o modo zera pontuação, checkpoints de corrida
e cooldowns de ação, mas preserva as posições. Humanos movem com
`movePlayer(playerId, deltaX, deltaZ)`: cada delta deve estar em `[-4, 4]`;
coordenadas inteiras X/Z resultantes são limitadas a `[-100, 100]`. O host move
bots por `advanceTick()`; `movePlayer` não aceita bot.

| Modo | Regras |
|---|---|
| Free roam | Humanos movem no plano X/Z limitado. Bots vagam uma unidade em X por tick, alternando direção conforme tick e ID. Não há ação de pontuação. |
| Race | Quatro checkpoints em ordem: `(-30,0)`, `(0,30)`, `(30,0)`, `(0,-30)`. Chegar a distância Manhattan 5 avança checkpoint; completar o circuito marca um ponto. Bots seguem o próximo checkpoint, uma unidade por eixo por tick. |
| Target practice | Três alvos fixos: ID 1 em `(-20,0)`, 2 em `(0,20)`, 3 em `(20,0)`. A ação humana `performMinigameAction(playerId, targetId)` marca ponto a distância Manhattan 8. Bots escolhem alvos por ciclo de tick/ID, caminham até eles e pontuam ao chegar. |
| Tag | A ação humana informa outro ID de jogador e marca ponto a distância Manhattan 4; o alvo volta ao spawn do slot. Bots perseguem o humano mais próximo e pontuam a distância 2. |

Ações humanas de minijogo exigem pelo menos 10 ticks do lobby desde a ação
anterior daquele ator. Alvo inválido, modo incorreto, ação fora de alcance,
bot usado como ator humano e espectador são rejeitados. A IA de bot é uma
simulação determinística pequena para o lobby; não é a IA de batalha WebSocket
nem a simulação completa do jogo.

#### API de chat em processo

`sendChat(playerId, message)` é global; `sendTeamChat` envia ao time do
remetente; `sendWhisper(playerId, recipientId, message)` fica visível somente
ao remetente e destinatário. O ring de 32 entradas armazena sequência global,
remetente, tick, canal, alvo e texto. Leia com `chatCount()` e índices
cronológicos `0..chatCount()-1` usando `chatSequenceAt`, `chatChannelAt`,
`chatSenderAt` e `chatMessageAt`, passando o ID de jogador que consulta.
Leituras inválidas/sem permissão retornam `-1`, `0` ou `""`, conforme o getter;
`chatVisibleTo` consulta a visibilidade explicitamente.

IDs de canal: 0 global, 1 time, 2 whisper. Chat de time exige time diferente de
zero (1–4); whisper exige outro jogador humano ativo, não bot nem o próprio
remetente. Espectadores não são remetentes nem leitores válidos de chat nesse
modelo. Mensagens vazias, controles e caracteres não ASCII são rejeitados.
Diferente do chat de rede, esta API em processo **não limita a frequência** de
envio; o chamador controla essa política. Depois de 32 mensagens, novas entradas
substituem as mais antigas; a sequência para em 1.000.000.

Os testes de lobby em `src/main.kf` cobrem admissão, vínculo identidade/nome,
capacidade, propriedade, visibilidade de time/whisper, wraparound do ring e os
três minijogos com pontuação. O modelo continua isolado até uma aplicação host
integrar transporte, UI e persistência.

## Console de batalha ao vivo 4v4

Compile o servidor e inicie o console interativo de batalha:

```bash
server_dir="$(mktemp -d -t kookie-web-server-XXXXXX)"
bash scripts/build_web_server.sh --output "$server_dir"
scripts/b2teams4.py "$server_dir/kookie-web-server" 8080
```

No navegador, abra **Configurações → Abrir console do jogo**, selecione
**Espectador** e conecte a `ws://SERVER_HOST:8080`. Execute `/b2teams4` para
criar quatro gansos no time vermelho e quatro gatos no azul, e assistir à
batalha nessa página; `/stop` desconecta os bots. A batalha usa duração
configurada em `bot_ai.json`. O console exige um espectador conectado, mas não
um processo CLI separado. A câmera acompanha o primeiro lutador vivo; **PREV/NEXT**
ciclam os jogadores e **FREE CAM** retorna à câmera livre. Os bots pontuam
power-ups elegíveis contra o combate usando valor do item, necessidade de vida,
buff ativo, perfil e desvio da rota; usam pulo, rolamento, dash,
voo/deslizamento, melee, tiro, especial e arremessáveis.

O comportamento dos bots é configurado em
`assets/prototype/runtime/bot_ai.json`; o build web o inclui e os pacotes do
servidor copiam a configuração para `config/runtime/bot_ai.json`. Browser e CLI
usam os mesmos perfis, pesos de agressividade/exploração/coleta/equipe, metas
persistentes, limiares de recuo, utilidade de itens, alcances, recargas e limites
de movimento. Edite o JSON para ajustar ambos; o CLI aceita `--bot-ai-config
CAMINHO` e substituições por sessão `--geese`, `--cats`, `--duration` e
`--ringout-only-deaths`.
No modo espectador, o HUD mostra lutadores vivos, gansos/gatos ativos, mapa,
fase e contagem regressiva, além de quedas recentes. O minimapa maior marca o
lutador seguido. Durante tentativas de reconexão, a última cena e a câmera
permanecem visíveis; desconectar manualmente limpa esses dados.

Os bots do navegador e do CLI começam com 100 de vida; o HUD mostra o mesmo
limite. Ele usa corações azuis para o time azul e vermelhos para o vermelho,
uma única caixa de munição para balas, sementes e bolas de fogo, e a fonte
ThaleahFat para números. Dano flutuante pode ser ativado/desativado em
Configurações. Acertos causam breve recuo e flash nos outros personagens; dano
no jogador local causa um flash vermelho e indicador direcional. Estrelas
orbitam personagens atordoados.
Com 100 de vida máxima, o combate Web limita o tiro comum a 15 de dano com
recarga de 12 ticks, melee básico a 15 com 18 ticks e ataques especiais a 24
ticks. Wool Mace tem limite de 20 de dano, sementes de melancia 25 e bolas de
fogo do Wizard Hat causam 20. A 60 Hz, essas recargas equivalem a
aproximadamente 200/300/400 ms. Isso corrige uma rajada observada sem recarga:
cinco tiros de 20 de dano em ticks consecutivos eliminaram um alvo com 100 de
vida em cerca de 83 ms. Dois testes 4v4 de 60 segundos registraram 1.184 e
1.096 snapshots em movimento; os mínimos foram 5/8 e 3/8 jogadores vivos,
225/800 e 165/800 de vida somada nos times, e nenhum atingiu o limite da
heurística de snowball. A amostra é limitada e usa apenas bots.

O pickup compartilhado de arremessáveis surge em posições seguras aleatórias e
seleciona entre caixa, pedregulho, bomba, pacote de farinha ou melancia.
Pressione a ação perto do item para pegá-lo, segure a mesma ação para carregar
força e solte para arremessar; o HUD mostra força e uma previsão parabólica de
queda. Bombas explodem e pacotes de farinha criam uma nuvem ao contato. Outros
itens atingem o alvo; melancias quicam uma vez e espalham quatro fatias, cada
uma recuperando um pouco de vida e munição de sementes. Arremessáveis não
explosivos podem deixar jogadores tontos brevemente. A fumaça de pulo, aterrissagem
e corrida é branca. Botões de ação touch podem ser reposicionados
individualmente. No desktop, A/D, setas esquerda/direita e movimento horizontal
do mouse seguem a direção convencional; os eixos touch permanecem inalterados.

O modo CLI também está disponível. No prompt `kookie>`, `/b2teams4` inicia
quatro gansos e quatro gatos, com limite de dois minutos. Use
`--geese N --cats N` para alterar os times (máximo de oito participantes no
total), `--duration 0` para remover os limites de tempo e eliminação e `--run`
para iniciar sem prompt. No modo sem limite, bots eliminados se desconectam e
entram novamente no mesmo time, continuando a luta até Ctrl+C.
`--wait-for-spectator` aguarda um espectador do navegador antes de criar os
bots e imprime o endereço WebSocket local (`ws://127.0.0.1:<porta>/spectate`).
O servidor escuta apenas em loopback; espectadores remotos precisam de um
encaminhador TCP ou proxy reverso até a porta local.

`--log CAMINHO` grava um snapshot JSON `kookie-battle-v1` por tick observado;
`--server-log CAMINHO` salva a saída do servidor separadamente.
`--keep-server` mantém o servidor ativo após uma partida com limite; os bots se
desconectam ao final. O analisador atual aceita somente logs 4v4; use snapshots
NDJSON diretamente para outros tamanhos de time.

Execute o smoke headless de 12 segundos com
`scripts/b2teams4.py "$server_dir/kookie-web-server" 8080 --smoke`. Ele verifica
movimento, dano, coleta de power-up, ações dos bots e animações de ataque/voo/
rolamento. A coleta/arremesso de itens é verificada separadamente por
`scripts/verify_web_multiplayer.py`; os bots podem não chegar ao pickup
compartilhado antes do fim de uma rodada curta.

O servidor carrega sete power-ups autoritativos: Coffee Mug, Jetpack, Megaphone,
Scuba Kit, Wool Ball, Coffee multiplayer e Wizard Hat. Coffee Mug aumenta a
velocidade; Wizard Hat concede cinco bolas de fogo. Sementes de melancia são
outro tipo de munição, obtido das fatias. A coleta e a expiração dos efeitos
são autoritativas e baseadas em ticks. Scuba reduz o consumo de oxigênio, mas a
simulação web não aplica dano por falta de oxigênio nem replica esse valor; por
isso, o efeito não aparece no HUD. Objetos de power-up não coletados e nomes/
temporizadores exatos de efeitos ativos não são replicados nem renderizados.

**Limite da evidência:** o gate `scripts/verify_kof_web_server.sh` qualifica o
servidor local; nem ele nem partidas somente com bots comprovam latência
WAN/tailnet ou equilíbrio de partidas humanas.


Clique em `CHECK GATEWAY` para consultar a rota configurada `GET /healthz`. Ela
informa transporte, protocolo, modo de admissão bearer e sessões ativas.
`GET /metrics` expõe contadores limitados, gauges de duração máxima desde a
inicialização e histogramas (`_bucket`, `_sum`, `_count`) para trabalho do tick,
atraso do tick, trabalho da simulação, montagem agregada de snapshots por tick
e envio agregado de snapshots por tick. Os limites cumulativos em nanossegundos
são 1, 2, 4, 8, 16, 20, 33, 50, 100 e 500 ms, mais `+Inf`. Os gauges
`kookie_gateway_slowest_tick_*` preservam as fases correlacionadas do tick com
maior duração total: número do tick, atraso, trabalho e construção da simulação,
aplicação de entradas, avanço da simulação, montagem/envio de snapshots,
destruição/seleção/configuração do mapa e restauração dos jogadores. Gauges
máximos separados registram a duração da destruição/seleção/configuração do mapa
e restauração. O trabalho do tick inclui o broadcast.
Máximos por cliente para montagem/envio continuam disponíveis separadamente.
Transições de mapa ignoram os casos de paridade de movimento do Box3D, executados na
inicialização. Elas reiniciam no próprio armazenamento a simulação existente, o
estado limitado de combate/espaço e os buffers de projéteis; não constroem uma
simulação substituta. Transições para o mesmo mapa mantêm a arena Box3D e as
definições de power-ups e líquidos carregadas na inicialização. Trocar de mapa
reconstrói a geometria da arena. A votação e o reinício da partida permanecem
iguais. Todos os valores reiniciam com o processo. O servidor Kof usa somente TCP
e suporta qualificação local com `ws://`; não oferece identidade hospedada,
admissão bearer ou TLS.

Execute o gate end-to-end do servidor Kof:

```bash
bash scripts/verify_kof_web_server.sh
```
O gate escolhe uma porta loopback livre por padrão; assim, um preview já ativo
não pode responder ao health check no lugar do processo sob teste. Defina
`KOOKIE_WEB_TEST_PORT` apenas quando precisar fixar a porta.


O gateway Python sem dependências continua como fixture legada de compatibilidade
para qualificação bearer-token e WSS. Ele não é o caminho do servidor Kof nem um
serviço de identidade/sessão de produção.

Para o gateway Python legado, qualifique a admissão por token com um bearer
limitado:

```bash
python3 scripts/kookie_websocket_session.py --port 8765 \
  --auth-token qualification-token
```

Para um arquivo local de credencial, mantenha o token fora dos argumentos do
processo:

```bash
printf '%s\n' qualification-token > gateway.token
chmod 600 gateway.token
python3 scripts/kookie_websocket_session.py --port 8765 \
  --auth-token-file gateway.token
```

O arquivo deve ser regular, ter modo `0600` ou mais restritivo e conter um
token válido; o gateway o relê a cada upgrade WebSocket. `--auth-token` e
`--auth-token-file` são mutuamente exclusivos.

Abra
`http://127.0.0.1:8080/?kookie_ws=ws://127.0.0.1:8765/session&kookie_token=qualification-token`.
O navegador negocia `kookie.v1` mais `bearer.<token>`; o gateway seleciona
`kookie.v1`. Um token ausente ou incorreto recebe rejeição HTTP `401` antes da
admissão da sessão WebSocket. Sem `--auth-token`, o gateway local mantém a
admissão somente por protocolo para qualificação do transporte.

Para qualificar WSS, forneça certificado e chave:

```bash
python3 scripts/kookie_websocket_session.py --port 8765 \
  --tls-certfile localhost.crt --tls-keyfile localhost.key \
  --auth-token qualification-token
```

Use `kookie_ws=wss://127.0.0.1:8765/session` no navegador e informe o token no campo
de autenticação da sessão. O bearer e o gateway são controles de qualificação;
a produção hospedada ainda exige serviço real de identidade/sessão,
observabilidade, política TLS de deploy e o serviço de servidor autoritativo.

A verificação do protocolo sem navegador é:

```bash
python3 scripts/verify_websocket_session.py
```

Esse caminho valida o limite do frame binário, checksum do handshake Kof,
resposta de admissão, heartbeat, eco do plano de jogo, snapshots de cena
autoritativos, rejeição/admissão por token configurado e rejeição de frame
malformado sem dependência Python de terceiros. Ele não substitui
`kof run src/main.kf --target native`; a produção hospedada ainda exige os
serviços de identidade/sessão e operações descritos abaixo.

O pacote publicado inclui um launcher nativo de atualização:

- Linux: `kookie-launcher`
- Windows: `kookie-launcher.exe` ou `kookie-launcher.cmd`

O launcher não exige Kof nem Python em runtime. Em cada início normal ele
consulta a API de releases do GitHub para `rufl/KOOKIE`, seleciona a release
publicada mais nova e não rascunho que contenha o pacote do alvo atual, o
manifesto assinado e sua assinatura, atualiza e então inicia o jogo. O canal
atual do pacote é `dogfood`; prereleases são incluídas intencionalmente. Ele
nunca baixa uma URL mutável `latest` sem assinatura.

O fluxo de atualização:

1. Valida URLs HTTPS (HTTP simples só é aceito em fixtures locais de teste).
2. Verifica a assinatura Ed25519 do manifesto com a chave pública embutida no
   launcher.
3. Transfere o arquivo para um diretório de estado privado e verifica tamanho
   exato e SHA-256 fornecidos pelo manifesto assinado.
4. Rejeita traversal, caminhos absolutos e symlinks; extrai em um diretório de
   staging novo e executa `kookie --package-smoke`.
5. Ativa atomicamente o pacote validado e mantém o marcador anterior.
No início, a versão de `PROVENANCE.txt` do pacote é um piso local: uma release
pública mais antiga ou igual não é ativada, evitando downgrade silencioso de um
pacote dogfood enquanto sua release mais nova ainda não foi publicada.


O estado fica em `$XDG_STATE_HOME/kookie` ou
`$HOME/.local/state/kookie` no Linux, e em
`%LOCALAPPDATA%\KOOKIE\state` no Windows. `--state-dir PATH` e
`KOOKIE_STATE_DIR` sobrescrevem esse local.

Comandos úteis:

```bash
./kookie-launcher              # atualiza e inicia
./kookie-launcher --check      # atualiza/verifica sem iniciar
./kookie-launcher --offline    # usa o pacote ativo sem rede
./kookie-launcher --self-test  # valida chave/alvo embutidos
```

Execute o fixture focado de atualização assinada local com:

```bash
bash scripts/verify_launcher.sh
```

No Windows, os argumentos são equivalentes no `.exe`; o
`kookie-launcher.cmd` apenas os encaminha. `--check` e `--no-launch` retornam
erro em vez de fazer fallback silencioso quando a atualização falha. Inícios
normais usam o último pacote ativo, se existir. O `kookie`/`kookie.exe` local
continua sendo o wrapper direto do jogo; `kookie --package-smoke` é o caminho
de qualificação sem gráficos.

O launcher é um binário nativo separado, não a GUI do ZTASH: reutiliza o modelo
de segurança de download, archive e rollback limitados do ZTASH sem tornar as
releases do KOOKIE dependentes de ZLAY, ZFONT, GLFW ou do build completo do
ZTASH. Atualmente os alvos são Linux e Windows x86_64.

O pacote de apresentação Windows exige uma sessão de desktop interativa para
criar a janela SDL/vídeo/GPU. Um receptor de serviço sem essa sessão não pode
passar uma ação `launch` completa; use o probe limitado `--package-smoke` para
qualificação do serviço. O launcher mantém inalterado o caminho desktop e
reporta uma saída não zero do jogo em dogfood, em vez de tratar uma falha de
apresentação headless como lançamento bem-sucedido.
O alvo JVM é usado para qualificação diferencial local e para o pacote de
compatibilidade Windows explícito:

```bash
kof run src/main.kf --target jvm
```

Ele não é fallback silencioso do Linux nem do perfil de apresentação SDL
nativo. Somente `--runtime jvm --target windows-x86_64` distribui uma JVM.

Execute a sonda focada de gameplay e replay com:

```bash
bash scripts/verify_interactions.sh
```

Execute a sonda focada de gansos contra bots, sessão e overlay com:

```bash
bash scripts/verify_goose_game.sh
```

Execute a sonda focada do lobby multiplayer e do placar com:

```bash
bash scripts/verify_multiplayer_ui.sh
```

## Kooker de conteúdo

O launcher de desenvolvimento admite somente os subconjuntos de fonte
limitados e documentados. Ele rejeita entradas inválidas, grandes demais ou
incompatíveis sem publicar um produto bem-sucedido.

```bash
scripts/kooker.sh cook map level.map level.kmesh
scripts/kooker.sh cook dust3d model.ds3 model.glb model.kmesh
scripts/kooker.sh cook blockbench character.bbmodel character.kchar
scripts/kooker.sh cook png texture.png texture.rgba.png
scripts/kooker.sh cook wav effect.wav effect.pcm16.wav
scripts/kooker.sh package 4 level.kmesh data/level.kmesh level.kpkg
scripts/kooker.sh inspect-package level.kpkg
scripts/kooker.sh validate-package kutter.kpkg
```

Os formatos de fonte são entradas de autoria, não formatos de pacote do
runtime. Os arquivos Linux incluem um `kooker` nativo para os comandos
`cook` acima; a montagem e a inspeção de pacotes continuam no launcher de
desenvolvimento JVM.

## Produtos KofScript offline e sandbox

O wrapper KofScript emite artefatos canônicos de comportamento, animação e
bytecode de sandbox sem duplicar seus schemas de runtime:

```bash
scripts/kookie_kofscript_builder.sh behavior build/enemy.kofart
scripts/kookie_kofscript_builder.sh animation build/player-animation.kofart
scripts/kookie_kofscript_builder.sh script build/bounty.kofart
```

Execute um artefato de sandbox contra um evento de domínio admitido em qualquer
alvo Kof:

```bash
scripts/kookie_kofscript_runtime.sh build/bounty.kofart 7 1 3 1 42 2 20
KOOKIE_KOFSCRIPT_RUNTIME_TARGET=native \
  scripts/kookie_kofscript_runtime.sh build/bounty.kofart 7 1 3 1 42 2 20
```

A VM tem fluxo somente para a frente, orçamentos fixos de
pilha/instruções/saídas e saídas protegidas por máscaras de capacidade. Ela não
tem opcode de filesystem, rede, handle nativo nem array bruto; a carga do
artefato ocorre fora da sandbox.

## Pacote Linux assinado

O builder de release exige uma árvore de fonte limpa, identidade exata do
código-fonte Kof, digest verificado da distribuição Kof e uma chave Ed25519
privada do owner:

```bash
KOOKIE_VERSION=0.1.0-dogfood.N \
KOOKIE_KOF_SOURCE_COMMIT=7c237861a9035d84b1f7ec4cfddd89daef4c6ddd \
KOOKIE_KOF_ARCHIVE_SHA256=<sha256-verificado-da-distribuicao> \
KOOKIE_KOF_ARCHIVE=/caminho/seguro/kof-0.6.6-linux-x86_64.tar.gz \
KOOKIE_SIGNING_KEY=/caminho/seguro/kookie-ed25519.pem \
scripts/package_kookie.sh --runtime native --target linux-x86_64
```

A chave privada deve ser um arquivo regular com modo `0600`. O builder também
precisa de Zig para compilar o launcher nativo de atualização. Ele emite um
arquivo direcionado ao Linux, assinaturas separadas do arquivo e do manifesto,
`SHA256SUMS`, uma chave pública e JSON de procedência. A procedência vincula o
commit limpo, o commit fixado do código-fonte Kof, o hash do JAR do compilador
e o hash do arquivo da distribuição.
O caminho e o digest do archive são conferidos, e seu `lib/kof.jar` deve bater
com o JAR do compilador instalado antes do pacote; metadata sozinho não é aceito.
Os gates de pacote do CI podem definir
`KOOKIE_PREBUILT_NATIVE_BUILD`/`KOOKIE_PREBUILT_NATIVE_MANIFEST` ou
`KOOKIE_PREBUILT_JVM_BUILD`/`KOOKIE_PREBUILT_JVM_MANIFEST` depois de compilar
`src` uma vez para aquele alvo. Cada manifesto deve coincidir com o commit
atual, o hash da árvore `src`, o alvo, a versão Kof, o commit-fonte Kof e o
SHA-256 do JAR do compilador. Manifesto ausente ou incompatível falha fechado;
o empacotamento local sem essas variáveis continua fazendo seu próprio build.
O toolchain do CI também armazena em cache a distribuição Kof imutável fixada
e os builds canônicos JVM/native de `src` pela identidade de fonte/toolchain.
Hits de cache ainda são conferidos pelo checksum do archive ou pelo manifesto
de identidade do build; miss mantém o build normal.


Todo arquivo Linux também contém o entrypoint nativo de atualização:
- `kookie-launcher`, que descobre a release assinada mais nova antes de iniciar
  o jogo do pacote;
- `kookie-server`, servidor de carga limitada independente de gráficos;
- `kooker`, kooker nativo e limitado de fontes;
- `kookie-simd-bench`, sonda de paridade e tempo escalar/SIMD.

O servidor informa contagens, orçamentos de trabalho, tempos
p50/p95/p99/máximo por tick, faixa de RSS, checksum e estabilidade lógica de
recursos. Ele é ferramenta de qualificação, não um serviço de hospedagem de
produção empacotado. A decisão de rota SIMD é saída de medição para sua carga
de redução exata, não uma afirmação de ganho geral.

## Pacote de conteúdo protótipo

O primeiro perfil de conteúdo adiciona um catálogo de assets limitado e
assinado em `content/prototype`. Ele inclui modelos GLB convertidos dos pacotes
modular e Classic64, o goose animado solicitado, PNGs VFX autorais, derivados
PNG limitados para runtime, saídas RGBA8 do kooker e os avisos de licença
originais. A opção é explícita para manter os pacotes existentes sem conteúdo:

```bash
KOOKIE_VERSION=0.1.0-dogfood.prototype \
KOOKIE_BUILD_ID=prototype-content \
KOOKIE_KOF_SOURCE_COMMIT=7c237861a9035d84b1f7ec4cfddd89daef4c6ddd \
KOOKIE_KOF_ARCHIVE_SHA256=<sha256-verificado-da-distribuicao> \
KOOKIE_KOF_ARCHIVE=/caminho/seguro/kof-0.6.6-linux-x86_64.tar.gz \
KOOKIE_SIGNING_KEY=/caminho/seguro/kookie-ed25519.pem \
scripts/package_kookie.sh --runtime native --target linux-x86_64 \
  --content prototype
```

Para executar a apresentação SDL nativa com os modelos de ganso e gato do
protótipo, gere explicitamente o perfil de apresentação:

```bash
KOOKIE_KOF_SOURCE_COMMIT=7c237861a9035d84b1f7ec4cfddd89daef4c6ddd \
KOOKIE_KOF_ARCHIVE_SHA256=<sha256-verificado-da-distribuicao> \
KOOKIE_KOF_ARCHIVE=/caminho/seguro/kof-0.6.6-linux-x86_64.tar.gz \
KOOKIE_SIGNING_KEY=/caminho/seguro/kookie-ed25519.pem \
scripts/package_kookie.sh --runtime presentation --target linux-x86_64 \
  --content prototype
```

`G1NativePresentation` resolve `goose.glb` e `cat.glb` pelo loader nativo
limitado e envia seus triângulos ao passe de mundo SDL_GPU. O perfil sem
conteúdo `none` mantém o fallback limitado de silhuetas procedurais e não
redistribui os modelos do protótipo.

O probe de apresentação trata o perfil de conteúdo como contrato de runtime:
`content=prototype` exige os dois modelos GLB nativos e suas contagens limitadas
de vértices; falha fechado se qualquer modelo estiver ausente ou inválido.
Somente `content=none` permite o fallback procedural de silhueta. A procedência
do pacote registra isso como
`prototype_models_policy=strict-native-required` ou `fallback-allowed`.


`assets/prototype/manifest.json` vincula caminhos de origem, SHA-256 dos
arquivos de origem, saídas convertidas, grades de frames e avisos de licença.
`PROVENANCE.txt` e o JSON assinado registram o digest determinístico da árvore
de conteúdo protótipo e as contagens de assets/arquivos.

Os avisos modular, Brackeys VFX e Classic64 identificam fontes CC0. A página do
goose não é CC0: permite uso comercial e edição, mas proíbe revender ou
redistribuir o arquivo do modelo. Ele permanece limitado ao protótipo por
solicitação explícita; não redistribua esse asset como CC0.

O catálogo protótipo também contém a fonte e o GLB do gato low-poly atribuído a
Prildarill. A página de origem permite uso e edição e diz que crédito não é
obrigatório; o KOOKIE mantém a atribuição voluntariamente. Não há licença SPDX
nem concessão explícita de redistribuição do arquivo bruto, portanto a fonte e
o GLB do gato permanecem apenas protótipo e não devem ser anunciados como CC0
ou como um pacote de assets independente.
Quando esse perfil está presente, a apresentação usa `goose.glb` e `cat.glb`.
Contagens limitadas de vértices, materiais, posição, direção, estado de
animação e estado de ataque/movimento passam pela API nativa verificada; os
buffers de staging do Kof não recebem malhas sem limite.

## Biblioteca de projetos do Kutter

A caixa **Projects** do Kutter web oferece uma biblioteca local ao navegador
com até 32 snapshots nomeados. **New blank arena** cria um nível mínimo com
um spawn de jogador e salva como projeto. **Save current as** cria uma cópia;
**Update selected** substitui o snapshot; **Rename selected** altera somente o
nome local no navegador; **Duplicate selected** duplica o projeto salvo com nova
identidade de documento e checksum, sem alterar o documento compartilhado ativo.
**Load selected** valida e importa o `.kutter` canônico pelo Kof. **Export selected** baixa
o mesmo formato binário; **Delete** remove só a cópia local.
Carregar ou criar um projeto substitui o único documento compartilhado em memória
do servidor e transmite a alteração aos editores conectados. Os snapshots do
navegador não são persistência no servidor, seletor de templates ou armazenamento
sincronizado na nuvem. O armazenamento depende da origem e do perfil do navegador;
exporte projetos importantes como arquivos `.kutter`. O menu File mantém a
importação e exportação do documento ativo.

No editor Web, Undo e Redo refletem independentemente o histórico compartilhado
do servidor e ficam desabilitados quando não há edição disponível naquela
direção ou quando a conexão cai.

No editor nativo, a barra atenua Undo e Redo separadamente quando o histórico
correspondente está vazio, sem apagar o destaque da seleção pelo teclado.

**Export library** baixa todos os projetos locais do navegador em um backup JSON
limitado (`kookie.kutter-project-library/v1`, máximo de 4 MiB). **Import
library** valida os metadados, o formato limitado e o checksum canônico de cada
documento e mescla sem sobrescrever projetos locais. Entradas idênticas de ID,
nome e conteúdo são ignoradas; conflitos rejeitam toda a importação. O limite de
32 projetos continua valendo. O backup transfere a biblioteca entre perfis de
navegador e é separado da persistência opcional de um documento único no servidor.

O servidor web também pode persistir seu único documento Kutter compartilhado
entre reinicializações. Defina `KOOKIE_KUTTER_PROJECT_FILE` como o caminho de um
arquivo `.kutter` gravável antes de iniciar `kookie-web-server`; o diretório pai
precisa existir. Sem a variável, a persistência no servidor fica desativada. O
servidor restaura e valida o arquivo antes de aceitar o estado do editor; um
arquivo inválido aborta a inicialização, sem substituí-lo silenciosamente.
Cada alteração canônica bem-sucedida é gravada em um arquivo temporário no mesmo
diretório e renomeada atomicamente. Falhas de gravação são registradas; o
documento em memória continua utilizável, mas a edição não sobreviverá a uma
reinicialização. Mantenha backup e restrinja a gravação ao operador do servidor.
Os botões nativos **SAVE** e **LOAD** gravam/leem o documento `.kutter`
canônico em `kutter-project.kutter`, no diretório de trabalho do processo. Save
sobrescreve esse único arquivo; copie-o para manter snapshots separados. Load
valida o documento temporário antes de substituir o estado do editor, então um
arquivo ausente ou inválido preserva o nível atual. A linha ao lado informa os
estados sem salvar, salvo, carregado e falha. Esse controle nativo não tem
seletor de arquivos, biblioteca de projetos nomeados nem garantia de gravação
atômica.

O navegador de assets do Kutter pesquisa o catálogo local empacotado e filtra
os 75 modelos por colisão sólida/decorativa ou prontidão para runtime. A seleção
mostra nome, caminho de origem, licença, papel de colisão e estado de runtime.
Modelos GLB prontos para runtime exibem uma prévia 3D ao vivo no cartão do asset;
modelos atribuídos são carregados na viewport WebGL, centralizados e ajustados ao
maior eixo de escala do nó, preservando as proporções originais. Assets sem
prontidão para runtime mantêm o marcador de tipo do catálogo; falhas de
carregamento mantêm o proxy de caixa. A visão geral nativa continua sendo 2D,
com footprints de proxies de caixa coloridos pela mesma paleta quantizada de 16
cores do passe 3D; o marcador selecionado mantém contorno de destaque e exibe a
cor do material no centro. O rótulo `2D PROXY VIEW` descreve apenas essa visão.
Um passe 3D nativo separado renderiza a geometria GLB atribuída do catálogo
modular, usando a cor preset do nó, sem as texturas ou materiais GLB embutidos.
O parser limita cada modelo a 32.768 vértices expandidos e o cache total a
32.768 vértices; assets incompatíveis, grandes demais, indisponíveis ou sem espaço
no frame usam proxies de caixa. O botão `C` alterna entre as 16 cores quantizadas
disponíveis na paleta nativa; o editor Web mantém edição RGB arbitrária.
Os painéis de ferramentas e de hierarquia/inspector do editor nativo podem ser
movidos independentemente arrastando o cabeçalho `MOVE`; suas posições duram
apenas pela sessão e ficam limitadas à tela. Na Web, barra de ferramentas e
camadas/propriedades também são movíveis separadamente, usando a alça ou as
setas (16 px; Shift+seta move 48 px). As posições Web persistem no navegador e
ficam limitadas à área após redimensionamento; **File → Reset panel positions**
restaura o layout. Nenhum renderer oferece encaixe ou reordenação dos painéis.

O inspector web também edita três cartões limitados de IA inimiga, por
prioridade: Attack em alvos visíveis dentro do alcance, Chase em alvos visíveis
dentro do alcance de percepção e o fallback obrigatório Investigate. Attack e
Chase podem ser desativados. **Save cards** valida e guarda o
`BoundedBehaviorProgram` no documento `.kutter` v4 canônico e o instala no
runtime de inimigos compartilhado do servidor web. **Install saved** reinstala
o programa salvo após reiniciar o runtime. É um editor visual específico para
IA inimiga, não o sistema de behaviors JavaScript arbitrários do GBNG; não edita
lógica de jogadores nem executa código arbitrário. Cartões e modelos vinculados
persistem nos snapshots locais e na exportação/importação `.kutter`. A gravação
em disco no servidor é opcional, conforme descrito acima.

## Dependências de desenvolvimento SDL3/SDL_mixer

Os gates Linux aceitam SDL 3.4.18 e SDL_mixer 3.2.4 via `pkg-config`. O
resolver compartilhado também aceita `KOOKIE_SDL3_PREFIX` e
`KOOKIE_SDL3_MIXER_PREFIX`, valida as versões exatas dos headers/metadados e
adiciona a biblioteca selecionada ao caminho do smoke local. Ele não aceita
silenciosamente um mixer antigo nem uma biblioteca de runtime não revisada.

Quando o host tem SDL3, mas não tem o pacote de desenvolvimento do SDL_mixer,
prepare o prefixo local fixado:

```bash
bash scripts/bootstrap_sdl3_mixer.sh
```

O bootstrap também exige CMake, um compilador C e `curl` ou `wget`; os arquivos
de desenvolvimento do SDL3 do host continuam necessários.

O bootstrap valida o SHA-256 do arquivo oficial SDL_mixer 3.2.4, compila os
backends WAVE e `stb_vorbis` incluído e instala no prefixo ignorado
`.kookie-deps/sdl3-mixer-3.2.4`. Para uma árvore de fontes revisada offline:

```bash
KOOKIE_SDL3_MIXER_SOURCE=/caminho/para/SDL_mixer-3.2.4 \
  bash scripts/bootstrap_sdl3_mixer.sh
```

### Música e SFX OGG Vorbis

O kooker de desenvolvimento admite OGG Vorbis limitado e preserva as páginas
validadas byte a byte:

```bash
scripts/kooker.sh cook ogg input.ogg cooked.ogg
```

O kooker valida o stream lógico Vorbis único, CRCs e sequência das páginas,
os cabeçalhos Vorbis, os limites de frames decodificados e comentários
opcionais `LOOPSTART`, `LOOPEND`/`LOOPLENGTH` em frames de amostra. O
SDL_mixer de runtime pré-decodifica o payload canônico com o backend
`stb_vorbis` fixado; início/fim/quantidade do loop são propriedades de frames de
amostra, não aproximações de relógio.

Para habilitar uma trilha OGG no adaptador nativo, defina o caminho antes de
iniciar:

```bash
KOOKIE_AUDIO_MUSIC_OGG=/caminho/absoluto/theme.ogg ./kookie
```

O catálogo existente `assets/audio/ui/*.ogg` é carregado como tracks SFX
pré-decodadas e expõe limites exatos de loop pela API nativa de clips de UI.
Para pacotes de apresentação ou Windows nativo, `package_kookie.sh` também
copia arquivos `.ogg` encontrados nos diretórios opcionais
`assets/audio/music/` e `assets/audio/sfx/`; o runtime só inicia
automaticamente a trilha configurada explicitamente.

O catálogo UI é material JDSherbert fornecido pelo usuário e atualmente não
possui termos de licença/redistribuição no repositório; seus 14 arquivos são
portanto um bloqueio para publicação, não uma dependência liberada. Metadados
SHA-256 dos cues não resolvem esse gate legal. Use as verificações semânticas
focadas durante o desenvolvimento:

```bash
bash scripts/verify_ui_library.sh
bash scripts/verify_ui_demo.sh
```

Não publique pacote contendo `assets/audio/ui/*.ogg` até registrar a licença
e a permissão de redistribuição do pack em `THIRD_PARTY_NOTICES.txt`.

Sem `KOOKIE_AUDIO_MUSIC_OGG`, os streams PCM gerados anteriormente de música e
efeitos permanecem inalterados.

Depois da preparação, `package_kookie.sh`, `verify.sh`, os gates nativos de
LAN externo e o gate do renderer G5 descobrem o prefixo automaticamente. O
pacote de apresentação continua incluindo somente as bibliotecas de runtime
SDL3/SDL_mixer resolvidas; libc e o loader dinâmico do host ficam fora do
arquivo.
O arquivo de apresentação também contém
`build/libkookie_persistence_adapter.so`; o owner de save Kof usa essa ponte
stateful única para staging, publicação e confirmação, enquanto o render SDL
permanece em `build/libkookie_sdl_adapter.so`.

## Pacote de apresentação SDL para Linux

Gere a apresentação persistente SDL3/SDL_GPU usada para qualificação visual
isolada e releases dogfood assinados:

```bash
KOOKIE_RUNTIME=presentation \
KOOKIE_VERSION=0.1.0-dogfood.N \
KOOKIE_KOF_SOURCE_COMMIT=7c237861a9035d84b1f7ec4cfddd89daef4c6ddd \
KOOKIE_KOF_ARCHIVE_SHA256=<sha256-verificado-da-distribuicao> \
KOOKIE_KOF_ARCHIVE=/caminho/seguro/kof-0.6.6-linux-x86_64.tar.gz \
KOOKIE_SIGNING_KEY=/caminho/seguro/kookie-ed25519.pem \
scripts/package_kookie.sh --runtime presentation --target linux-x86_64
```

Para smoke de extração e assinaturas de um pacote em árvore limpa:

```bash
KOOKIE_KOF_ARCHIVE_SHA256=<sha256-verificado-da-distribuicao> \
KOOKIE_KOF_ARCHIVE=/caminho/seguro/kof-0.6.6-linux-x86_64.tar.gz \
KOOKIE_KOF_SOURCE_COMMIT=7c237861a9035d84b1f7ec4cfddd89daef4c6ddd \
KOOKIE_SIGNING_KEY=/caminho/seguro/kookie-ed25519.pem \
scripts/verify_linux_presentation_package.sh
```

Para um artefato de release, gere dois pacotes byte-a-byte idênticos e escreva
o conjunto verificado em um diretório de saída vazio:

```bash
KOOKIE_VERSION=0.1.0-demo.N \
KOOKIE_KOF_ARCHIVE_SHA256=<sha256-verificado-da-distribuicao> \
KOOKIE_KOF_ARCHIVE=/caminho/seguro/kof-0.6.6-linux-x86_64.tar.gz \
KOOKIE_KOF_SOURCE_COMMIT=7c237861a9035d84b1f7ec4cfddd89daef4c6ddd \
KOOKIE_SIGNING_KEY=/caminho/seguro/kookie-ed25519.pem \
scripts/build_demo_release.sh \
  --target linux-x86_64 \
  --version 0.1.0-demo.N \
  --output /tmp/kookie-demo-linux
```

O builder exige árvore limpa e não afirma evidência de GPU nativa do alvo.
O lote de qualificação de 2026-10-02 passou
`verify_linux_presentation_package.sh` com um prefixo temporário fixado de
SDL_mixer 3.2.4. Verificou arquivo assinado, extração segura e package-smoke no
checkout atual; não comprovou GPU Linux com capacidade de apresentação nem a
release pareada final em árvore limpa.

Esse perfil exige SDL 3.4.18, SDL_mixer 3.2.4, `glslc`, `spirv-val`,
compilador C e `pkg-config`. O arquivo contém a aplicação Kof de menu/jogo,
adaptador SDL, shaders SPIR-V validados, o manifesto/header de reflexão de
shader, SDL3 e SDL_mixer. Ele usa o loader dinâmico e a libc do host.
Arquivos de apresentação também incluem `DEMO_CONTROLS.txt`. O comando padrão
usa o perfil de conteúdo `none` e não redistribui assets do protótipo; passe
`--content prototype` para empacotar explicitamente a demo com os modelos de
ganso e gato.

### Controles

- Menu principal: setas ou WASD.
- Selecionar: Enter, Espaço ou clique do mouse.
- Voltar: Escape.
- `Play`: encounter autoritativo local servidor listen/cliente; voltar com
  Escape e entrar novamente em `Play` redefine o encounter limitado.
- Gameplay: `W`/`S` movem para frente/trás e `A`/`D` fazem strafe relativo
  ao olhar horizontal do mouse; o olhar vertical inclina a câmera de follow em
  terceira pessoa, a roda do mouse aplica zoom e a colisão criada para a arena
  para o spring arm em paredes e rampas. As consultas segmento/triângulo são
  contínuas em ponto fixo limitado e então resolvidas na amostra segura anterior.
- Disparo: `F` ou botão esquerdo do mouse. Salto: `Espaço` ou `Ctrl`.
- Opções: 1280×720 até 2560×1440, janela/sem borda/tela cheia exclusiva,
  volumes separados para efeitos e música e três tamanhos de texto.
- Acessibilidade: escala do HUD (`SMALL` 85%, `MEDIUM` 100%, `LARGE` 115%),
  visibilidade do mapa tático e texto de alto contraste. As mudanças entram ao
  vivo na shell de apresentação e mantêm os orçamentos fixos de staging.
- Multiplayer: Host, Join e Leave com campos editáveis de IPv4 e porta.
  Depois que o peer conectar, selecione `READY` nos dois clientes antes de
  abrir o gameplay; o lobby mostra identidade limitada, contagem de jogadores
  e placeholder honesto de ping até existir RTT.
- Durante o gameplay, `Tab` alterna a tela de jogadores com nome, status, score,
  vida, K/D e ping. `--` significa que o RTT ainda não está disponível.

Mudanças de vídeo só são efetivadas em Apply. Os pacotes do lobby usam tags
SipHash e sequências contra replay. Uma chave compartilhada configurada de 128
bits autentica peers; o fallback local apenas detecta corrupção acidental. O
lobby não fornece criptografia nem identidade pública.
### Qualificação da GUI

O polimento da shell e as configurações de acessibilidade são cobertos pelos
probes limitados de modelo/staging:

```bash
bash scripts/verify_font_ui.sh
bash scripts/verify_multiplayer_ui.sh
bash scripts/verify_goose_game.sh
```

O probe de multiplayer faz staging das telas principal, opções, acessibilidade,
multiplayer e Kutter nos caminhos JVM e nativo. A validação gráfica DEVE usar
`overzeer-isolated-display`; Xvfb simples ou o desktop ativo não são evidência.

Na workstation atual, a tentativa isolada de 2026-10-02 foi bloqueada de forma
fail-closed por pressão total de I/O (`62.54%` bloqueado), e o orquestrador
completo excedeu separadamente o orçamento sensível à pressão do p95 da
simulação (`4153us > 4000us`). O pacote local `0.1.0-gui.1` passou extração
assinada e package-smoke, mas a evidência nativa de apresentação GPU continua
aberta.

Um registro anterior de qualificação focada passou 512 ticks medidos com p95 de
`3624us`, p99 de `3689us` e máximo de `3899us` sob o orçamento declarado de
`4000us`. O resultado mais recente abaixo o substitui para o código atual; o
excesso anterior do orquestrador completo continua registrado como sensível à
pressão.

A execução nativa focada mais recente, após a otimização do caminho
autoritativo, usa a janela de qualificação do pacote: 128 ticks de aquecimento
e 512 medidos. Ela registrou p50/p95/p99/máximo de `3805/3925/3958/4936us`,
checksum da carga `217802`, assinatura de recursos `520690` e crescimento/faixa
de RSS de 64 KiB sob o orçamento inalterado de p95 de `4000us`.
`scripts/verify_package.sh` usa a mesma janela em vez de uma amostra curta sob
pressão de cold start.
A rota escalar de inimigos, o cache da posição do alvo e as atualizações
agrupadas dos checksums de loot/cena preservam o checksum `217802` da carga
JVM/nativa.

O commit de fonte atual também possui o pacote local de qualificação somente
nativo `0.1.0-perf.2`, com SHA-256 do arquivo
`3d40aa2c012e610c460379c5ca0c62ecf0cc30b6bba57165bfe45c2dee8c8014`.
O package-smoke extraído e o gate de p95 do servidor dedicado empacotado
passaram; ele não é uma release pública nem um artefato de apresentação.

### Sessão WAN simples de gansos

Execute o rendezvous UDP autenticado em um host Linux alcançável:

```bash
KOOKIE_TRANSPORT_KEY_HEX=00112233445566778899aabbccddeeff \
python3 scripts/kookie_rendezvous.py --bind 0.0.0.0 --port 47101
```

O rendezvous recusa chave ausente, malformada ou composta só de zeros e nunca
expulsa uma sala existente de dois jogadores quando um terceiro usa o mesmo
código.

Inicie o cliente Linux ou Windows `presentation` com a mesma chave:

```bash
export KOOKIE_WAN_RENDEZVOUS=1
export KOOKIE_RENDEZVOUS_HOST_IPV4=203.0.113.20
export KOOKIE_ROOM_CODE=4107
export KOOKIE_PLAYER_NAME_ID=1
export KOOKIE_TRANSPORT_KEY_HEX=00112233445566778899aabbccddeeff
./kookie
```

Use `Multiplayer > Host` em um cliente e `Multiplayer > Join` no outro.
Depois que ambos mostrarem o peer conectado, selecione `READY` nos dois
clientes para abrir o gameplay. `Tab` abre a tela determinística de jogadores;
Escape volta ao menu e selecionar `Play` inicia um encounter local novo.

O rendezvous autentica o envelope UDP fixo, registra cada endpoint público,
envia o endpoint do peer e não retransmite tráfego. Depois disso os clientes
enviam datagramas autenticados diretamente para um hole punch UDP simples.
É best-effort: NAT simétrico, UDP bloqueado ou algumas topologias CGNAT exigem
encaminhamento de porta ou endereço LAN direto. Não há relay, criptografia,
serviço de identidade ou proteção DDoS de produção. Deixe
`KOOKIE_WAN_RENDEZVOUS` ausente para o modo LAN direto.

O gameplay usa snapshots autoritativos tipados e bundles de input em passo
fixo. Cada bundle repete até três inputs ordenados e carrega o último ACK de
snapshot; o host retorna um ACK de input. Ticks mais novos substituem snapshots
antigos, enquanto uma sequência de estado maior pode substituir a amostra mais
recente no mesmo tick para diagnósticos de ciclo de vida ou de comando obsoleto.
Esta é a camada limitada de confiabilidade sobre o envelope UDP autenticado. O
wire não é compatível com QUIC.

O host retém um histórico limitado de posições de 12 ticks para compensação de
latência do hitscan. Ele deriva o tick de rewind do atraso confirmado pelo
snapshot e usa a distância histórica entre origem e alvo; clientes renderizam
posições remotas seis ticks atrás do tick vivo. Esses limites são determinísticos
e não fornecem semântica sub-tick de QUIC.

Restaurar um checkpoint anterior de replay limpa as amostras de rewind do futuro
descartado antes de retomar o avanço em passo fixo.

O pacote Linux também contém `kookie-rendezvous.py`; o rendezvous roda em Linux
enquanto os dois clientes podem rodar em Linux ou Windows.


### Executar o dogfood Linux publicado atualmente

O dogfood público mais recente é
[`0.1.0-dogfood.63`](https://github.com/rufl/KOOKIE/releases/tag/0.1.0-dogfood.63).
Ele é um pré-release pareado assinado para Linux/Windows x86-64, construído a
partir do commit de fonte
`3bd382a072817fe545ae9a80abfd1dd344878ada`. Para candidatos novos, use o
`RELEASE_QUALIFICATION.json` assinado como identidade da release. Para validar
o pacote Linux publicado, baixe os assets e execute:

```bash
sha256sum --check SHA256SUMS
openssl pkeyutl -verify -rawin -pubin \
  -inkey kookie-0.1.0-dogfood.63-linux-x86_64.pub.pem \
  -in SHA256SUMS -sigfile SHA256SUMS.sig
openssl pkeyutl -verify -rawin -pubin \
  -inkey kookie-0.1.0-dogfood.63-linux-x86_64.pub.pem \
  -in kookie-0.1.0-dogfood.63-linux-x86_64.tar.gz \
  -sigfile kookie-0.1.0-dogfood.63-linux-x86_64.tar.gz.sig
tar -xzf kookie-0.1.0-dogfood.63-linux-x86_64.tar.gz
cd kookie-0.1.0-dogfood.63-linux-x86_64
./kookie
```

O arquivo inclui SDL3, SDL_mixer e os adaptadores nativos, mas usa o
loader/libc dinâmico do host e exige uma GPU Linux suportada para apresentação.
O pacote comprova integridade do artefato e comportamento do package; a
evidência de hardware só é autoridade quando o
`RELEASE_QUALIFICATION.json` assinado a retém.

## Pacotes Windows x86-64

### Compilador Kof PE/COFF alcançável

A ponte fixada do compilador reduz o grafo alcançável da IR Kof otimizada para
C11 determinístico e usa Zig 0.17.0 para emitir um objeto COFF AMD64 e um PE
de console Windows:

```bash
scripts/kof_pe_build.sh caminho/para/main.kf --output build/kof-pe
scripts/verify_kof_pe_backend.sh
```

A saída standalone contém `kof-module.c`, `kof-module.obj` e `kof-module.exe`.
Com `--library`, a saída contém o módulo C/objeto e a entrada exportada
`kookie_kof_gameplay_main` para um host nativo. O gate retido gera duas vezes,
verifica reprodutibilidade byte a byte e cabeçalhos PE/COFF, compara a saída
gerada com o oráculo Kof JVM e comprova a rejeição de IR de ponto flutuante com
`PE001`.

O alvo alcançável cobre o grafo atual de gameplay/apresentação do KOOKIE:
classes e campos, alocação de objetos e arrays, valores
inteiros/Boolean/String, locais, aritmética, desvios, loops,
`print`/`println`, `length`/`charAt` de String e FFI integral. Ele continua
fail-closed para IR de ponto flutuante, exceções capturáveis/concorrência e FFI
não integral. As alocações geradas duram até o processo terminar; o alvo é
para a carga de gameplay limitada, não para um serviço sem limite.

O probe de apresentação usa `BoundedHostSessionSaveCoordinator` no caminho
alcançável pelo PE. O Kof codifica e valida o wire limitado; FFI integral
verificado permite que o adaptador nativo faça staging/leitura dos bytes do
schema e a publicação durável sem FFI de `File` ou `String`. Os probes nativos
G7 e o smoke Play de G0 verificam restauração de inventário em sessão nova.

A qualificação de persistência PE sem SDL é:

```bash
bash scripts/verify_pe_durable_save.sh
```

### Runtime Kof SDL nativo

Gere o runtime Kof SDL nativo a partir dos pacotes oficiais de desenvolvimento
MinGW do SDL 3.4.18, SDL_mixer 3.2.4, FreeType e HarfBuzz:

```bash
KOOKIE_WINDOWS_SDL_PREFIX=/caminho/para/SDL3/x86_64-w64-mingw32 \
KOOKIE_WINDOWS_SDL_MIXER_PREFIX=/caminho/para/SDL3_mixer-3.2.4/x86_64-w64-mingw32 \
KOOKIE_WINDOWS_FREETYPE_PREFIX=/caminho/para/freetype/x86_64-w64-mingw32 \
KOOKIE_WINDOWS_HARFBUZZ_PREFIX=/caminho/para/harfbuzz/x86_64-w64-mingw32 \
KOOKIE_KOF_SOURCE_COMMIT=7c237861a9035d84b1f7ec4cfddd89daef4c6ddd \
KOOKIE_KOF_ARCHIVE_SHA256=<sha256-verificado-da-distribuicao> \
KOOKIE_KOF_ARCHIVE=/caminho/seguro/kof-0.6.6-linux-x86_64.tar.gz \
KOOKIE_SIGNING_KEY=/caminho/seguro/kookie-ed25519.pem \
scripts/package_kookie.sh --runtime native --target windows-x86_64
```

O pacote liga o objeto PE completo de gameplay e apresentação Kof de `src/` ao
`kookie.exe`, junto ao adaptador nativo SDL3/SDL_mixer. O Kof é responsável pela
política de menu, lobby e gameplay. Ele contém `kookie.exe`, as DLLs SDL,
licenças e procedência; não contém JDK. O smoke do pacote imprime
`KOOKIE native Kof PE gameplay verified` após inicializar SDL.

### Runtime Kof JVM incluído

O perfil de compatibilidade empacota o artefato JVM do Kof com um runtime
OpenJDK Windows x64 exato:

```bash
KOOKIE_WINDOWS_JAVA_ARCHIVE=/caminho/para/OpenJDK27U-jre_x64_windows_hotspot_27_35.zip \
KOOKIE_WINDOWS_JAVA_ARCHIVE_SHA256=e9cf542d5ffe2a894637b18c27a7802853976deaa3abe3e04dfbb8a307a145dd \
KOOKIE_KOF_SOURCE_COMMIT=7c237861a9035d84b1f7ec4cfddd89daef4c6ddd \
KOOKIE_KOF_ARCHIVE_SHA256=<sha256-verificado-da-distribuicao> \
KOOKIE_KOF_ARCHIVE=/caminho/seguro/kof-0.6.6-linux-x86_64.tar.gz \
KOOKIE_SIGNING_KEY=/caminho/seguro/kookie-ed25519.pem \
SOURCE_DATE_EPOCH=<timestamp-unix> \
scripts/package_kookie.sh --runtime jvm --target windows-x86_64
```

O builder verifica o digest do arquivo, caminhos ZIP seguros, metadados de
release Windows x86-64, o PE `java.exe` e os arquivos legais preservados do
runtime. Ele gera e executa o smoke de um `kookie.jar` executável canônico e
escreve um ZIP assinado, ordenado deterministicamente e com timestamps
normalizados. O pacote contém `kookie.cmd`, `kookie.jar`, `runtime/`,
`JAVA_RUNTIME.txt`, licenças e procedência; a máquina de destino não precisa de
Java instalado separadamente. `runtime/legal` e `runtime/NOTICE` são a
autoridade para as licenças do OpenJDK incluído.

Esse perfil executa o núcleo Kof sem gráficos. Ele não substitui o shell SDL
nativo do Windows nem afirma ter backend de gameplay/apresentação SDL no
Windows. `scripts/verify_windows_jvm_package.sh` gera o pacote duas vezes,
compara todos os artefatos assinados, verifica as assinaturas e executa o JAR
empacotado.

### Pacote de apresentação PE/SDL_GPU nativo

O perfil de apresentação reduz o probe nativo de apresentação SDL e seu grafo
de gameplay alcançável para PE, liga estaticamente o adaptador SDL3/SDL_mixer e
inclui os produtos de shader SPIR-V e DXIL:

```bash
KOOKIE_WINDOWS_SDL_PREFIX=/caminho/para/SDL3/x86_64-w64-mingw32 \
KOOKIE_WINDOWS_SDL_MIXER_PREFIX=/caminho/para/SDL3_mixer-3.2.4/x86_64-w64-mingw32 \
KOOKIE_WINDOWS_FREETYPE_PREFIX=/caminho/para/freetype/x86_64-w64-mingw32 \
KOOKIE_WINDOWS_HARFBUZZ_PREFIX=/caminho/para/harfbuzz/x86_64-w64-mingw32 \
KOOKIE_DXC=/caminho/para/dxc \
KOOKIE_KOF_SOURCE_COMMIT=7c237861a9035d84b1f7ec4cfddd89daef4c6ddd \
KOOKIE_KOF_ARCHIVE_SHA256=<sha256-verificado-da-distribuicao> \
KOOKIE_KOF_ARCHIVE=/caminho/seguro/kof-0.6.6-linux-x86_64.tar.gz \
KOOKIE_SIGNING_KEY=/caminho/seguro/kookie-ed25519.pem \
SOURCE_DATE_EPOCH=<timestamp-unix> \
scripts/package_kookie.sh --runtime presentation --target windows-x86_64
```

`glslc` e `spirv-val` devem estar no `PATH`. `scripts/verify_windows_presentation.sh`
gera o pacote duas vezes, compara todos os artefatos assinados, valida caminhos
ZIP seguros e licenças e verifica o PE nativo, as import libraries SDL, as
entradas SPIR-V/DXIL e o manifesto de reflexão de shaders. `KOOKIE_RUN_WINE=1`
adiciona o smoke de compatibilidade opcional, exigindo `wine` e
`overzeer-isolated-display`.

Para evidência de hardware-alvo, defina `KOOKIE_RUN_NATIVE_PRESENTATION=1` e
forneça `KOOKIE_WINDOWS_PRESENTATION_ISOLATION_WRAPPER`. O wrapper revisado
deve fornecer display/sessão Windows privada, timeout limitado e limpeza
completa da árvore de processos; o script executa o `kookie.exe` extraído,
valida os markers D1 e o screenshot P6 e retém `native-evidence.json`.

Quando `KOOKIE_RUN_WINE=1`, o smoke isolado de apresentação também exige o
marcador `KOOKIE G7 native presentation durable save verified`. Isso exercita a
ponte escalar de save segura para PE pelo caminho Play empacotado; o owner G0
publica ao sair do gameplay/fechar a janela e restaura ao iniciar/reentrar no
processo. Isso não substitui a evidência de hardware/GPU Windows nativo.

Para o artefato Windows publicável, use o builder determinístico de árvore
limpa:

```bash
KOOKIE_WINDOWS_SDL_PREFIX=/caminho/para/SDL3/x86_64-w64-mingw32 \
KOOKIE_WINDOWS_SDL_MIXER_PREFIX=/caminho/para/SDL3_mixer-3.2.4/x86_64-w64-mingw32 \
KOOKIE_DXC=/caminho/para/dxc \
KOOKIE_KOF_SOURCE_COMMIT=7c237861a9035d84b1f7ec4cfddd89daef4c6ddd \
KOOKIE_KOF_ARCHIVE_SHA256=<sha256-verificado-da-distribuicao> \
KOOKIE_KOF_ARCHIVE=/caminho/seguro/kof-0.6.6-linux-x86_64.tar.gz \
KOOKIE_SIGNING_KEY=/caminho/seguro/kookie-ed25519.pem \
scripts/build_demo_release.sh \
  --target windows-x86_64 \
  --version 0.1.0-demo.N \
  --output /tmp/kookie-demo-windows
```

O lote histórico `.38` passou
`verify_windows_presentation.sh` com prefixes MinGW SDL3/SDL_mixer e DXC
fixados. Isso comprova somente o caminho de artefato PE/SDL/SPIR-V/DXIL
assinado e reprodutível; evidência nativa Windows de input/áudio/GPU/driver e
smoke interativo fora do checkout continuam sendo gates para cada candidato.

O comando escreve arquivo assinado, manifesto do pacote, chave pública,
assinaturas destacadas, `SHA256SUMS`, `BUILD_SUMMARY.txt` e
`QUALIFICATION_MANIFEST.json`. A evidência nativa Windows só é autoridade
quando o `RELEASE_QUALIFICATION.json` pareado a retém.

Em uma GPU Windows suportada com o wrapper nativo isolado revisado, o smoke
executa a mesma entrada Kof PE nativa que possui a janela SDL, staging de cena
GPU, fila de áudio, reload do kutter e os marcadores de gameplay. O pacote não
tem dependência JVM. Esta é evidência específica do alvo; não deve ser
generalizada para outras combinações de SO/GPU ou para qualificação de
WAN/segurança.

### Workflow de release demo pareada
Para os paths exatos da workstation, os checks de readiness, a configuração dos secrets e os comandos de disparo, veja [RELEASE_OPERATIONS.md](RELEASE_OPERATIONS.md).

`.github/workflows/release_demo.yml` é um workflow disparado manualmente e
aprovado manualmente. Ele gera os pacotes Linux e Windows de forma
independente e só publica uma pré-release pareada depois da aprovação do
ambiente `kookie-demo-release`.

O workflow exige runners self-hosted com labels `kookie-demo-release`,
`linux`/`windows` e `x64`. O job hospedado `toolchain` constrói o Kof `0.6.6`
a partir do commit de fonte fixado, envia o archive com `SHA256SUMS` e
`SOURCE_COMMIT`, e cada job self-hosted de alvo verifica e usa esse artefato
exato. Os runners não precisam de archive Kof, Zig ou secret de digest Kof
pré-instalados.

O runner Linux também precisa de arquivos de desenvolvimento SDL3 fixados,
`overzeer-isolated-display`, `gamescope`, um nó de renderização utilizável e
seu nó DRM primário pareado. O wrapper versionado
`scripts/linux_gamescope_isolated_display` fornece o compositor headless
Wayland/Xwayland privado; o smoke de release usa o backend X11 do SDL através
do servidor Xwayland do Gamescope dentro dele. O workflow prepara o prefixo
fixado do SDL_mixer quando a entrada `pkg-config` está ausente. O runner
Windows também precisa dos prefixes MinGW SDL3/SDL_mixer, `KOOKIE_DXC`, Git
Bash, Windows PowerShell 5 e `pkg-config`; os prefixos FreeType/HarfBuzz
configurados também devem conter `freetype2.pc`, `harfbuzz.pc`, suas import
libraries MinGW, headers e todas as DLLs de runtime de texto. O wrapper Windows
versionado possui o desktop privado, o timeout e a limpeza da árvore de
processos. O smoke nativo Windows registra a identidade PNP do adaptador PCI e
a versão do driver.

O `verify.yml` hospedado constrói o archive Kof fixado uma vez por execução e
executa em paralelo os jobs static/JVM, native/package e Windows JVM. O job
static tem orçamento de 20 minutos, o Windows JVM de 30 minutos e o
native/package de 90 minutos porque a geração de código native do Kof é
materialmente mais lenta. Archives Zig e JRE Windows são cacheados por SHA-256
e revalidados a cada uso; o preflight registra hardware e disco livre.

Configure o secret de repositório `KOOKIE_SIGNING_KEY_PEM`. O digest do Kof é
gerado e verificado a partir do artefato de toolchain de cada execução; ele não
é um secret estático do repositório. Use `publish=false` para qualificação
somente de artefatos. Use `publish=true` apenas depois de reter evidência
nativa Linux e Windows de inicialização/input/áudio/GPU no registro da release.

### Sondas runtime G6

```bash
bash scripts/verify_g6_runtime.sh
```

O comando qualifica jobs seguros, ativação de KofScript em pacote/sessão,
reabertura persistente do Kutter e o canal WAN de janela fixa. WAN significa
endpoint IPv4/UDP direto autenticado, retry e backpressure limitados; não há
alegação de NAT traversal, relay, confidencialidade ou resistência a DDoS.

## Papéis para qualificação em LAN externa

Gere separadamente o bundle de papéis JVM para Windows:

```bash
scripts/package_external_lan_roles.sh \
  --version 0.1.0-external-lan.1 \
  --build-id "${KOOKIE_BUILD_ID:-local}" \
  --output release/external-lan
```

O arquivo contém JARs de host/cliente e launchers `.cmd` para Windows, mas não
inclui chave de transporte nem manifesto de execução. Ele é ferramenta de
qualificação entre hosts, não um pacote de produto KOOKIE. Evidência operacional
fica fora deste repositório. Revalide um bundle local com:

```bash
python3 scripts/verify_external_lan_evidence_bundle.py \
  /caminho/para/external-lan-evidence.tar.gz
```

Execute a regressão multiprocesso na mesma máquina com:

```bash
KOOKIE_EXTERNAL_LAN_TARGET=jvm \
KOOKIE_EXTERNAL_LAN_MODE=processes \
bash scripts/verify_external_lan.sh
```

Use `KOOKIE_EXTERNAL_LAN_TARGET=native` para o caminho nativo. Evidência na
mesma máquina continua como `externalHostExecution=unproven`.
O caminho de aceitação G3 nessa regressão inclui eliminação→drop→coleta→
equipamento sob autoridade do servidor, os tipos de destinatário `7`/`8` e
save/reload por schema no host de moeda, item gerado, equipamento, skill e
recompensa reivindicada. O validador registra esse round trip em
`g3SaveReload`; isso não transforma evidência na mesma máquina em uma
alegação sobre hosts físicos separados.


## Gate de verificação do repositório

O gate completo é uma verificação final de pre-commit. Em sessões Pi, ele exige
a permissão única `/precommit-matrix` do usuário:

```bash
bash scripts/verify.sh
```

Durante a implementação, execute somente a menor verificação focada que
comprove o comportamento alterado.

O gate do GitHub Actions também executa `scripts/verify_kof_pe_backend.sh`.
As verificações PE leem diretamente os headers COFF/PE; não dependem do texto
específico que `file` emite para um objeto COFF AMD64.

## Isolamento da qualificação gráfica

Nunca execute verificações gráficas do KOOKIE contra o desktop ativo ou os
monitores físicos. Forneça um wrapper de isolamento descartável e revisado por
`KOOKIE_PRESENTATION_ISOLATION_WRAPPER`; ele deve oferecer sockets privados de
display e sessão, timeout limitado e limpeza completa da árvore de processos.

Verificações SDL offscreen comprovam ciclo de vida e recursos GPU, não
apresentação numa janela real. Use `KOOKIE_SDL_VIDEO_DRIVER=x11` somente num
ambiente isolado capaz de apresentar. Defina
`KOOKIE_SCREENSHOT_PATH=/caminho/absoluto.ppm` para reter um frame qualificado.
