# Arquitetura do projeto KOOKIE

Status: **arquitetura-alvo viva; a implementação limitada de G0–G6 está completa dentro dos limites de qualificação documentados**.


Este documento é a autoridade de arquitetura no nível do projeto. Os
experimentos detalhados de aceitação permanecem em
[ENGINE_PLAN.md](ENGINE_PLAN.md).

## 1. Limite do produto

KOOKIE é um motor FPS 3D verdadeiro, com prioridade para multiplayer e orientado
a conteúdo, compatível com os conjuntos de regras de boomer-shooter,
looter-shooter e ARPG-FPS sobre uma única base de simulação e conteúdo.

Toda partida é uma sessão de rede:

- O modo para um jogador é um servidor local em modo listen mais um cliente local por meio de transporte de loopback serializado.
- O modo LAN é um servidor host mais clientes locais e remotos.
- O modo dedicado é um servidor sem interface mais clientes remotos.

Não existe um caminho privilegiado de simulação offline.

## 2. Decisões arquiteturais

1. **Monólito modular:** um runtime Kof, uma simulação autoritativa, módulos
   estáticos, sem ABI de plugin dinâmica inicialmente.
2. **Autoridade do servidor:** o servidor é responsável pela simulação, persistência,
   RNG, combate, inventário, progressão, geração do mundo e autoridade de extensões.
3. **Propriedade do Kof:** o comportamento de CPU pertencente ao motor permanece em `.kf`.
4. **Fronteira nativa fina:** o código nativo adapta mecanismos de SDL/GPU/áudio/fonte/imagem; não é responsável pela jogabilidade nem pelos algoritmos de cena.
5. **API de extensão estável:** extensões públicas usam IDs versionados, consultas,
   comandos, eventos, registros e instantâneos, em vez de arrays internos.
6. **Dados em primeiro lugar:** pacotes de conteúdo são validados, versionados,
   organizados em namespaces e publicados atomicamente antes da admissão pelo runtime.
7. **Comportamento limitado:** filas, memória, tamanhos de pacotes, contagens de entidades, trabalho de scripts e efeitos de extensões têm limites explícitos e resultados de falha.
8. **Nenhuma autoridade oculta:** renderizador, cliente, editor, áudio e mods não podem
   alterar silenciosamente o estado autoritativo do servidor.

### Composição medida das fontes

`scripts/report_code_mix.py` mede linhas físicas de fonte no working tree atual
em `src`, `probes`, `apps`, `native`, `scripts` e `tooling`. O relatório inclui
fontes não rastreadas e exclui saída gerada de build. Resultado atual:

| Grupo | Arquivos | Linhas | Participação |
|---|---:|---:|---:|
| Kof (`.kf`) | 170 | 83.128 | 77,89% |
| KofScript (`.ks`) | 4 | 764 | 0,72% |
| C/header (`.c`, `.h`) | 17 | 8.660 | 8,11% |
| Ferramentas shell (`.sh`) | 55 | 8.103 | 7,59% |
| Ferramentas Python (`.py`) | 21 | 4.346 | 4,07% |
| Ponte PE Java (`.java`) | 1 | 1.504 | 1,41% |
| Shaders GPU | 8 | 215 | 0,20% |
| **Total** | **276** | **106.720** | **100%** |

A fatia de runtime (Kof/KofScript/C/shaders, excluindo ferramentas de build e a
ponte PE) tem 92.767 linhas: Kof 89,61%, KofScript 0,82%, C/header 9,34% e
shaders 0,23%. Isso mede composição; não é uma afirmação de performance.

Não traduza código apenas para aumentar a porcentagem de Kof. SDL/SDL_GPU,
SDL_mixer, Winsock, durabilidade de filesystem, agendamento de threads,
intrínsecos SIMD, shaders e marshalling de buffers/ponteiros permanecem nativos.
KofScript continua sendo a camada limitada de comportamento/artefatos; não é
substituto de loops quentes compilados em Kof. O executável Windows agora entra
em `probes/g0_native_presentation/main.kf`; `native/kookie_pe_entry.c` e
`native/kookie_sdl_adapter.c` são somente mecanismos de ABI/plataforma. Cena
GLB, meshes, hierarquia, normalização, UV, amostragem de clipes autorados
`LINEAR`/`STEP` e deformação de pose limitada por pesos em CPU ficam em
`src/content/glb_model.kf`. Ele também possui a descoberta limitada de arquivos,
os bytes GLB e a seleção do intervalo de imagem. O adapter SDL recebe somente
os bytes PNG validados do gato por uma ABI escalar de staging.
Os produtos de shader continuam sendo uma exceção gráfica explícita. A lista em
`native/shaders/kookie_shader_products.json` é construída por
`scripts/shader_pipeline.py`; o SPIR-V é validado e refletido em
`kookie_shader_manifest.json` empacotado e em um header C gerado. O adapter SDL
consome somente metadados mecânicos gerados e handles de GPU. Kof continua
responsável pela semântica de câmera/projeção, staging limitado, seleção de
material/passe e ordenação de renderização; ele nunca faz parse nem composição
de SPIR-V no runtime.

A pinagem ativa do Kof4j `1.0.0-RC-3` é o release oficial
`kof-1.0.0-RC-3-linux-x86_64`, no commit de fonte
`a97b9ae77808e42e0a6949e4ab9ffcd794b99604`. O
`scripts/verify_simd_dispatch.sh` qualifica o caminho síncrono e limitado de
producer/copy-back `Buffer(U8)` em JVM e native x86-64; o suporte cross continua
sem qualificação. O caminho selecionado `GPU_SCENE_VERTEX_V1` é um batch de
copy-in síncrono com storage próprio do C. O gate focado do adapter nativo e
renderer Vulkan passou com evidência local em `Intel(R) Graphics (ARL)`, uma
draw call, 984 instâncias e p95 de frame de `1710` microssegundos. Ownership
assíncrono ou de payload retido genérico continua sem qualificação, e hardware
mais amplo/apresentação multiplataforma continuam gates de release. Por isso o
KOOKIE mantém `FrameStaging`/wires de conteúdo como arrays limitados possuídos
pelo Kof, usa memória possuída pelo C no trabalho nativo e conserva o adapter
escalar verificado.

No startup, `main.kf` transfere cada GLB limitado
como palavras de 32 bits empacotadas, desempacota para bytes possuídos pelo Kof
e faz o parse da cena; somente o intervalo PNG validado do cat volta ao SDL para
decodificação. Nenhum ponteiro nativo de modelo nem callback de cena/vértice
atravessa a ABI. Veja
[KOF4J_UI_MIGRATION](KOF4J_UI_MIGRATION.md) para a decisão versionada de
buffers e a fronteira reutilizável de UI/áudio.
O trabalho restante de batch e transporte está em
[KOF_NATIVE_BOUNDARY_PLAN](KOF_NATIVE_BOUNDARY_PLAN.md) e é limitado por
[KOF_NATIVE_BOUNDARY_SPEC](KOF_NATIVE_BOUNDARY_SPEC.md).


## 3. Modelo de camadas

```mermaid
flowchart TB
    Tools[Authoring and build tools\nBlender / TrenchBroom / kooker / kutter]
    Packages[Validated versioned packages\ncontent identity and manifests]
    Extensions[Extension API\ndata / Kof modules / future sandbox]
    Server[Authoritative server session\nfixed tick and world state]
    Client[Client session\ninput, prediction, reconciliation]
    Core[Kof core\nIDs, storage, math, clock, commands, events, RNG]
    Browser[Browser presentation\nKofJS, WebSocket, WebGL2 3D\nGLB skinning, animation, VFX]
    Native[Native presentation adapter\nSDL3, SDL_GPU, audio, fonts, images]
    GPU[GPU/audio/window mechanisms]

    Tools --> Packages
    Packages --> Server
    Packages --> Client
    Extensions --> Server
    Extensions --> Client
    Core --> Server
    Core --> Client
    Server --> Client
    Client --> Browser
    Client --> Native
    Browser --> GPU
    Native --> GPU

```

### Núcleo Kof

Contratos estáveis e com poucas dependências:

- IDs seguros contra geração e armazenamento tipado.
- Núcleos matemáticos e buffers temporários pertencentes ao chamador.
- Relógio fixo e política de ticks.
- Comandos de entrada e eventos de domínio.
- Fluxos determinísticos de RNG.
- Limites, resultados de capacidade e política de estouro.
- Validação de revisão/geração.
- Handles públicos, visões de consulta, buffers de comandos e instantâneos.

O núcleo não importa jogabilidade, renderização, código de UI, código do editor
nem handles nativos.

### Módulos do servidor

O servidor é responsável pelo estado mutável autoritativo:

- `world`: entidades, estado do nível, consultas espaciais e colisão.
- `gameplay`: movimentação, armas, dano, IA, encontros e interações.
- `arpg`: itens, afixos, habilidades, progressão, status e saque.
- `content`: definições, admissão de pacotes, migrações e identidade.
- `session`: admissão, propriedade do tick, replicação, persistência e papéis.
- `extensions`: registros, verificações de capacidade e execução de extensões do servidor.

Os sistemas do servidor leem o estado aprovado, emitem comandos limitados e
confirmam mutações em fases de tick definidas. IDs estáveis e ordenação declarada
desempatam conflitos.

### Módulos do cliente

O cliente não possui nenhum estado autoritativo do jogo. Ele possui:

- Captura de entrada da plataforma.
- Comandos de entrada marcados com o tick.
- Predição local onde explicitamente permitida.
- Aplicação de instantâneos e reconciliação.
- Extração de renderização/áudio/UI.
- Extensões de apresentação exclusivas do cliente.

A predição do cliente nunca decide dano, saque, inventário, progressão ou
persistência do mundo.

### Módulos de apresentação

`render`, `audio`, `animation` e `ui` consomem instantâneos/eventos somente para leitura:

```text
server snapshot/events
        ↓
client prediction/reconciliation
        ↓
render/audio/UI extraction
        ↓
visibility, sorting, batching and pass policy
        ↓
checked native adapter
```

A apresentação não pode gravar em arrays autoritativos nem conceder resultados de jogabilidade.

O slice limitado implementado segue essa fronteira: resoluções autoritativas de
combate emitem registros `ImpactPresentationEvent` monotônicos; lotes ordenados
de feedback levam cada evento confirmado às filas limitadas de HUD/áudio do cliente.
O HUD deriva geometria limitada por tick de acerto/eliminação/dano, além de
estados de conexão, encounter, ameaça/derrota de elite/chefe,
inventário/equipamento/skill/loot G3 e publicação de criador G4 distinguíveis
pela forma. Overflow de apresentação é diagnosticado e nunca desfaz estado
autoritativo. Portas 3D criadas adicionam um cuboide de 36 vértices à malha
mundial da arena com 142 vértices únicos e 178 triângulos; a extração envia
534 vértices triangulados da arena e 36 da porta em um passe dedicado, e depois
envia billboards de atores e o HUD de
372 vértices em um passe de overlay. O pipeline mundial SDL_GPU nativo recebe
coordenadas autorais brutas, uma matriz view-projection, um atlas de materiais
texturizado gerado e um alvo D16 de profundidade. Os níveis Y autorais incluem
um piso inferior, plataformas elevadas e superfícies de sala superior, então a
geometria room-over-room é resolvida pela câmera/profundidade da GPU, não por
projeção inteira para a tela. Kof possui a entrada da câmera e a extração
mundial; o adaptador nativo possui apenas recursos, uploads e submissão GPU.

### Investigação do Blockcraft: lições de apresentação limitada

A investigação do Blockcraft fornece somente observações de design; ela não
altera a divisão de autoridade nem as afirmações de implementação do KOOKIE.
O runtime usa um framebuffer/alvo de renderização interno cujas dimensões podem
ser menores que a viewport CSS/janela, e depois o apresenta no tamanho da
janela; a filtragem nearest/pixelated é uma política de apresentação. Para o
KOOKIE, qualquer alvo interno futuro e contrato explícito e limitado de
visão do frame/apresentação pertencem à apresentação do cliente e permanecem
limitados por `FrameStaging`/wires de conteúdo como arrays possuídos pelo Kof.
O código nativo valida escalares verificados, copia buffers limitados para
armazenamento possuído pelo C, e o SDL_GPU faz upload/draw/present. GPU ou
WebGL é mecanismo de apresentação, nunca autoridade de jogabilidade.

Kof continua responsável pela extração de renderização, culling, ordenação e
política de passes; o lado nativo fornece somente mecanismos de apresentação.

A política do cliente PODE expor controles limitados de orçamento de renderização
para resolução interna, FOV, distância de renderização e framerate máximo.
Esses controles afetam somente o trabalho de extração e apresentação, não a
simulação autoritativa. A arquitetura atual permanece com uma única thread Kof;
trabalho independente por tiles é somente uma futura fronteira limitada, não
um recurso atual nem evidência para jobs nativos sem qualificação.

Observou-se `bcPresent(ptr,w,h,smooth)` do Blockcraft como um framebuffer WASM
copiado para staging persistente de bytes em JavaScript, seguido de upload de
textura WebGL e desenho de um triângulo em tela cheia. Isso estabelece um
caminho de apresentação/blit, não rasterização de cena pela GPU nem um algoritmo
específico de rasterização do WASM. O WASM removido/ofuscado não expôs um
algoritmo confiável de tiles/binning; o KOOKIE não faz essa afirmação e não
adiciona um rasterizador de CPU.

Nenhum código, WASM ou asset do Blockcraft é importado ou copiado. Os créditos
públicos identificam uso privado/não comercial e não fornecem licença de
redistribuição para seus assets; portanto nenhum código ou asset é reutilizado
sem liberação separada de licença e proveniência.


### Adaptador nativo

A pilha nativa é SDL3 + SDL_GPU + SDL_mixer 3.2.4, com Vulkan/SPIR-V primeiro.
Bibliotecas futuras distribuídas devem continuar permissivas; os candidatos
atuais incluem FreeType/HarfBuzz, SDL3_image e zstd.

O adaptador é responsável por:

- Janela e consulta de eventos.
- Recursos de GPU e submissão.
- Mecanismos de dispositivo/mixagem de áudio.
- Mecanismos de composição/rasterização de fontes.
- Mecanismos de decodificação de imagens.
- Registros verificados de recursos nativos.

O adaptador não é responsável por entidades, colisão, jogabilidade, semântica de
conteúdo, política de renderização ou lógica de salvamento. A travessia nativa
usa escalares verificados, tokens e buffers limitados; nenhum ponteiro Kof bruto
ou callback é retido.

A fronteira do compilador Windows consome IR otimizada do frontend Kof exato e
fixado e emite C11 determinístico e COFF AMD64. Builds standalone emitem PE de
console; builds de biblioteca exportam `kookie_kof_gameplay_main` para um host
nativo. O subconjunto alcançável admitido cobre as classes do gameplay/
apresentação atual, objetos heap, arrays, valores integral/Boolean/String,
fluxo de controle, impressão, indexação de String e FFI SDL integral. IR de
ponto flutuante, exceções capturáveis e concorrência ainda falham de forma
fechada com `PE001`. O C gerado é um intermediário do compilador, não uma
segunda autoridade de engine escrita à mão.

## 4. Modos de runtime

```mermaid
flowchart LR
    Input[Client input] --> Encode[Command codec]
    Encode --> Transport[Loopback or LAN transport]
    Transport --> Server[Authoritative server tick]
    Server --> Snapshot[Snapshot and event codec]
    Snapshot --> Predict[Client prediction and reconciliation]
    Predict --> Present[Render / audio / UI]
```

### Servidor local em modo listen

O processo do jogador contém:

```text
server world
client presentation world
loopback transport
```

O transporte ainda codifica e decodifica mensagens limitadas. Ele pode evitar a
latência física de soquetes, mas não pode passar referências do mundo diretamente.

### Host LAN

O host contém um servidor autoritativo e um cliente local. Os pares remotos usam
o mesmo protocolo de cliente. O host não é confiável apenas porque também
renderiza um cliente local; a autoridade permanece na sessão do servidor.

### Servidor dedicado

O servidor dedicado não exige recursos gráficos e executa os mesmos módulos de
servidor, admissão de conteúdo, funções de extensão, sistema de salvamento e
código de replicação.

### Matriz de alvos de runtime

O cliente e a autoridade são selecionados independentemente da simulação. O
`BoundedSessionRuntimePlan` limitado em `src/session/runtime_plan.kf` rejeita
rotas que exigiriam que um navegador lançasse um processo ou misturassem os
planos de controle e de jogo:

| Cliente | Autoridade | Plano de controle | Plano de jogo | Apresentação |
|---|---|---|---|---|
| KofJS no navegador | Remota hospedada | WSS | WSS | Three.js/WebGL2, GLSL ES 3.00 |
| WebView desktop zero-native | Remota hospedada | WSS | WSS | Host Native SDK, shaders web |
| WebView desktop zero-native | Sidecar local | IPC tipado do host | WebSocket localhost | Host Native SDK, shaders web |
| Desktop native | Remota hospedada | WSS | WSS; UDP native opcional | SDL3/SDL_GPU, produtos de shader native |
| Cliente SDL Android | Remota hospedada | WSS | WSS | SDL3/SDL_GPU, produtos de shader native |
| Desktop native ou Android | Autoridade local | loopback | loopback | SDL3/SDL_GPU, produtos de shader native |
| Navegador ou WebView zero-native | Host par-a-par | sinalização WSS | canal de dados WebRTC | Renderização web, shaders web |

O navegador nunca inicia nem associa o servidor autoritativo. Uma sessão local
zero-native pede ao `ServerManager` do host por IPC tipado; o host possui o
sidecar Kof sem interface e expõe somente a conexão de jogo serializada. Os
pares remotos usam o mesmo protocolo de jogo. WebRTC é uma rota opcional de host
par-a-par: ICE coleta candidatos com STUN e usa TURN como fallback quando os
candidatos diretos falham. Isso não é hole punching UDP bruto.

Os clientes web e native compartilham semântica de sessão e esquemas wire Kof,
não objetos de GPU nem binários de shader. O cliente de navegador atual usa um
renderer WebGL2 direto com shaders GLSL ES 3.00; uma camada de cena Three.js
continua sendo uma escolha futura opcional. Clientes desktop e Android native
mantêm SDL3/SDL_GPU e o pipeline existente de shaders SPIR-V/DXIL/native. Kof
continua dono da política de câmera, material e replicação nos dois lados.

### Contrato de transporte

O protocolo é independente do transporte:

- O plano de controle é confiável e ordenado: criação da sessão, admissão,
  handshake, entrada/saída, negociação de capacidades e ciclo de vida no host.
- O plano de jogo carrega inputs, snapshots e eventos serializados em passo
  fixo. WSS é a base para clientes de navegador, zero-native, native hospedado
  e Android; loopback é usado somente em uma rota de autoridade
  local/em-processo.
- WebRTC é reservado para dados de jogo hospedados por um par, depois da
  sinalização WSS e da negociação ICE. STUN descobre candidatos; TURN fornece
  o fallback de relay necessário.
- UDP native autenticado é uma otimização posterior explícita, não o contrato
  do navegador. A implementação IPv4/UDP direta existente continua sendo um
  caminho dogfood qualificado e não é WSS, WebRTC, relay ou traversal de NAT.
- Campos explícitos de tick, sequência, confirmação, baseline e revisão de
  conteúdo permanecem idênticos em todos os transportes de jogo.
- Tamanho de pacote, trabalho de decode, comprimento de fila e quantidade de
  entidades são limitados.
- Comandos obsoletos, handles inválidos, conteúdo incompatível e capacidades
  não suportadas são rejeitados antes da mutação autoritativa.

### Servidor web local sob posse do Kof

O caminho local de qualificação da cena completa mantém a autoridade no Kof:
`apps/web_server/main.kf` possui as rotas HTTP, o upgrade WebSocket, o
decode/encode limitado de frames, o handshake, o estado autoritativo e as
respostas de health/metrics. `native/kookie_web_server.zig` implementa o
mecanismo de transporte pela ABI C estável de `native/kookie_web_server.h`:
sockets TCP, I/O limitado, timeouts, framing WebSocket e digest SHA-1. Não
possui política de sessão ou gameplay. `scripts/build_web_server.sh` compila
o adaptador com Zig e o empacota com o executável Kof; a qualificação
`scripts/verify_kof_web_server.sh` passa com 8 jogadores e 4 espectadores.

`native/kookie_box3d.zig` compila contra os fontes Box3D 0.1.0 fixados e
vendorizados pelo DINX e expõe uma ABI limitada para varredura de cápsula.
Passam os testes isolados de aterrissagem, geometria inválida e malha de rampa.
Uma sondagem diferencial da arena G1 real falha: após 15 ticks na rampa desde
`(16,1,68)`, o Kof resolve `(30,4,68)` e o Box3D resolve `(30,0,68)`. Portanto,
o movimento de produção continua no `FpsMovementController` e no resolvedor de
triângulos do Kof; a troca quebraria a travessia da rampa. Box3D não é o backend
de colisão de produção até passar paridade de rampas/degraus G1, sondagem do
chão, contatos entre atores e determinismo.
O controlador compartilhado `FpsMovementController`, em passo fixo, agora usa
aceleração direcional aérea maior (`2`, antes `1`) e alterna a gravidade perto
do ápice enquanto o salto está pressionado, acrescentando no máximo três ticks
fixos de sustentação. Coyote time e buffer de pulo continuam em 100 ms; soltar
o botão ainda encurta o arco. Snapshots online replicam esse resultado
autoritativo para ambos os renderers.


Esse servidor local é somente TCP e é qualificado com `ws://`. Ele não afirma
identidade hospedada, admissão bearer ou terminação TLS. A matriz de runtime
continua usando WSS para sessões de navegador hospedadas; o gateway Python
abaixo fica apenas como fixture de compatibilidade bearer/WSS sem dependências
até existir a fronteira hospedada de identidade/sessão.

A saída do navegador é uma UI KofJS limitada e um cliente WebGL2 direto em
`apps/web_alpha/webgl_renderer.js`. Usa handshake WebSocket binário, snapshots
autoritativos, entrada por teclado/botão/mouse, pointer lock e HUD acessível.
O snapshot completo tem base de 19 palavras, até oito registros de jogador/
boneco de 8 palavras, trailer de estado variável de 4 palavras e estado limitado
de projéteis, arremessáveis, impactos, pickup, munição de sementes e fatias de
melancia. O limite de 320 palavras cobre a cena máxima configurada (305
palavras: oito atores, 12 projéteis, quatro arremessáveis, oito impactos e
quatro fatias).

Os GLBs de ganso/gato usam `JOINTS_0`/`WEIGHTS_0`, paletas inverse-bind
limitadas a 32 juntas e clipes TRS autorados `LINEAR`/`STEP`. Snapshots carregam
postura, vida, time e animação do ator; o navegador amostra os clipes autorados
quando disponíveis e usa rolamento procedural sem clipe. O servidor deriva
natação do estado submerso e usa caminhada para movimento comum. O navegador
carrega o albedo UV autorado do ganso e exibe corações de vida por time, números
de dano, feedback de acerto e efeitos de arremesso/tontura. A exibição de
números de dano é uma opção persistente em Configurações. Valores do HUD e
números de dano usam ThaleahFat; ela não é a fonte de corpo nem a fonte display
padrão.

O servidor autoritativo admite oito jogadores e quatro espectadores. Ele possui
movimento, times, vida (máximo 100), combate, efeitos de power-up, arremessáveis
compartilhados aleatórios, decisões dos bots e replicação. Carrega sete
definições de power-up: Coffee Mug, Jetpack, Megaphone, Scuba Kit, Wool Ball,
Coffee multiplayer e Wizard Hat. Um pickup compartilhado escolhe aleatoriamente
bomba, pacote de farinha, melancia, caixa ou pedregulho. Melancias quicam uma
vez e geram quatro fatias coletáveis de vida/sementes. SDL native e WebGL
consomem os mesmos snapshots; não executam simulações online independentes.
Isso é paridade semântica de renderização, não equivalência pixel a pixel.

`src/session/lobby_server.kf` define `DedicatedLobbyServer`, um **modelo em
processo**, não um serviço de rede ativo nem o backend da partida WebSocket.
Uma instância admite oito jogadores no total (owner e bots incluídos), quatro
espectadores separados somente leitura, nomes ASCII únicos ignorando caixa e
registro opcional de até 256 identidades confiadas pelo chamador. Esse registro
sobrevive ao stop/start da sala no mesmo objeto, não ao reinício do processo.
O owner gerencia bots (`addbot NOME [red|blue|yellow|green]`, `delbot SLOT`),
atribui um de cinco times e seleciona free roam, race, target practice ou tag;
movimento e pontuação determinísticos dos bots avançam somente quando o host
chama `advanceTick()`. Chat global/time/privado usa ring em memória de 32
mensagens com filtragem de visibilidade. Testes Kof cobrem admissão/capacidades,
transferência de propriedade, identidade, chat e resultados de minijogos.
O modelo não tem transporte, renderer, persistência nem integração com
navegador/RCON; a
[referência completa do lobby](RUNNING_AND_PACKAGING.md#dedicatedlobbyserver-em-processo)
documenta API, limites e regras.

O servidor WebSocket do jogo oferece chat global, de time e sussurros privados,
seleção opcional de time e histórico em memória limitado a 32 mensagens, com
filtragem autoritativa por destinatário. Mensagens aceitam 1–80 caracteres
ASCII imprimíveis e são limitadas a uma por remetente a cada seis ticks de
simulação. O histórico é reproduzido apenas para destinatários autorizados pelo
canal atual e não é persistente. Global chega a jogadores e espectadores
conectados; Team chega a jogadores dos times Red/Blue selecionados; Whisper
chega somente ao remetente e ao jogador ativo escolhido. Espectadores só podem
usar Global. O navegador exibe IDs numéricos temporários, não identidades
autenticadas. Não há contas, bloqueio/edição de mensagens ou moderação separada.

A rota `/session` permanece sem autenticação e não verifica o token opcional do
navegador. `/admin` é um RCON separado e desativado por padrão: exige
`KOOKIE_RCON_SECRET` com 32–128 caracteres de `[A-Za-z0-9._~-]`, compara o
subprotocolo WebSocket `rcon.<segredo>` em tempo constante e só está disponível
pelo listener vinculado ao loopback. O papel **Remote administrator** abre
`/admin`; o console aceita `/help`, `/status`, `/say <texto>`,
`/team <id-jogador> <free|red|blue>`, `/kick <id-jogador>` e `/mapvote start`.
`/say` anuncia texto global de 1–80 caracteres ASCII imprimíveis; `/status`
mostra tick e contagens de jogadores/espectadores; `/team` atribui free-for-all,
Red ou Blue; `/kick` remove um jogador; `/mapvote start` inicia o intervalo de
votação. Os comandos não diferenciam maiúsculas de minúsculas. RCON usa um único
segredo compartilhado, sem permissões por operador, limite de tentativas ou
auditoria. Acesso remoto exige proxy reverso TLS/WSS autenticado; o backend não
termina TLS nem protege `/session`. Os comandos `addbot`/`delbot` e minijogos
do lobby em processo não são expostos a clientes WebSocket.

A partida registra G1 Central Pool e G2 Ruins com colisão no servidor e
renderização compartilhada com o navegador. Após 2.400 ticks ativos (120
segundos a 20 Hz), ou início administrativo, um intervalo de 300 ticks (15
segundos) aceita um voto por jogador conectado. Votos e contagens são
replicados; empate mantém o mapa atual. As transições reiniciam a simulação
existente e os estados limitados de combate, espaço e projéteis no próprio
armazenamento. Transições para o mesmo mapa mantêm a arena Box3D; trocar de mapa
reconstrói a geometria. Jogadores reaparecem e o estado da partida reinicia antes
do jogo continuar. É uma rotação limitada a dois mapas, não um lobby persistente,
fila ranqueada ou registro geral de mapas.

O cliente bloqueia os controles de gameplay até receber a cena completa, oferece
reconexão automática limitada com estados visíveis de carregamento/falha e
persiste localmente preferências de minimapa, pointer lock, movimento reduzido,
visibilidade de números de dano e layout touch. Cada botão de ação pode ser
reposicionado separadamente; os eixos de teclado e mouse permanecem inalterados.
O navegador exige WebGL2 para a cena 3D e falha fechado quando esse renderer
está indisponível.

O gateway Python de qualificação legado suporta terminação WSS opcional, admissão
limitada por bearer e rotas
`GET /healthz` e `GET /metrics`:
`--auth-token` exige o subprotocolo WebSocket `bearer.<token>` do navegador
junto com `kookie.v1` e rejeita tokens ausentes ou incorretos antes da admissão.
`--auth-token-file` fornece o mesmo contrato sem expor o token nos argumentos
do processo; exige arquivo regular com modo `0600` ou mais restritivo e é relido
a cada upgrade. Health informa somente metadados limitados de prontidão; metrics
expõe contadores limitados.
Ele ainda não fornece o serviço de identidade/sessão de produção, ciclo de vida
de credenciais, observabilidade de deploy, processo host zero-native ou serviço
de sinalização WebRTC da matriz-alvo; essas são fatias de entrega separadas
sobre este contrato de rotas.


O protocolo G2 implementado usa comandos fixos de 11 palavras e estado de
jogador/progressão com 20 palavras específico por destinatário. Uma mensagem
dinâmica do encounter com checksum usa `20 + 8N` palavras para até 32 inimigos;
cada entrada contém ID estável, papel, estado, alvo, vida e posição 3D inteira.
Uma mensagem ordenada de feedback usa `6 + 11F` palavras para até 16 eventos de
impacto. A entrada envia baselines válidos no tick zero de gameplay, feedback e
encounter. O decode valida a mensagem inteira antes da mutação, admite geração
antes da sequência, rejeita estado obsoleto ou com lacunas e não trata
apresentação descartada como falha do estado autoritativo.

Antes de snapshots ou comandos de gameplay, cada endpoint remoto troca um
handshake limitado de controle de compatibilidade. A oferta do cliente tem 18
palavras: framing, sequência, a identidade exata
`BoundedContentCompatibility` de 13 palavras e checksum. A resposta do servidor
tem 7 palavras com estado aceito/rejeitado, diagnóstico, sequência e checksum da
identidade do servidor. Decode, checksum, sequência e comparação exata da
identidade terminam antes de o endpoint ficar pronto; divergências e ofertas
malformadas recebem resposta de rejeição e não podem avançar o gameplay. O
framing SipHash do transporte fornece autenticação e integridade dos pacotes. O
checksum de compatibilidade identifica conteúdo e detecta erros; ele não é um
autenticador criptográfico. Processos de papéis JVM e nativos usam o mesmo
caminho wire; a evidência G4 atual não retém uma execução recente em três
máquinas.

O lobby de apresentação e a tela de jogadores permanecem na mesma fronteira
Kof-first. `Play` local usa o caminho autoritativo servidor listen/cliente;
partidas remotas usam `Host/Join` e nunca ignoram a admissão da sessão.
`MatchLobbyState` possui ciclo fixo de dois jogadores, identidade de sala/nome,
flags ready/unready, contagem de peers, ping e erros de transporte explícitos.
O gameplay não pode entrar até que os jogadores local e remoto conectados
definam seus flags de prontidão.
`MatchScoreboardState` possui linhas fixas e ordenação determinística; seu wire
limitado carrega schema, tick, sequência, identidade, flags, vida, estatísticas
de score, ping e tick de último avistamento antes de aceitar um checksum da
mensagem inteira. Somente o host publica o score de gameplay; o cliente rejeita
snapshots obsoletos, duplicados, malformados, acima da capacidade ou adulterados
antes de substituir suas linhas. `Tab` é apenas um evento de borda nativo;
visibilidade e geometria da tela continuam sendo estado Kof. Ping `--` é medida
desconhecida, nunca latência inventada. Esta fatia não promete master server,
relay ou RTT medido.

A biblioteca de rede de terceiros é selecionada depois da validação do protocolo
e da prova de loopback, não antes.

## 5. Arquitetura de extensões

As extensões têm dois níveis de API:

- APIs privadas de módulos internos, otimizadas para o mecanismo.
- Uma API pública versionada, que deve permanecer estável durante refatorações
  internas.

Camadas de extensão:

### Pacotes de dados

Itens, armas, inimigos, encontros, níveis, materiais, dados de UI,
localização, receitas, progressão e esquemas. Os IDs são
namespaced, por exemplo, `example_mod:plasma_rifle`.

### Módulos Kof confiáveis

Extensões `.kf` compiladas estaticamente podem registrar componentes, sistemas,
IA, geração de mundo, comandos, serializadores, ferramentas de editor,
migrações de salvamento e codecs de rede.

### Comportamento KofScript em sandbox

`BoundedKofScriptProgram` é a camada de bytecode sem recompilação. Seu artefato
canônico declara uma assinatura de evento de domínio, fluxo somente para a
frente, orçamentos de pilha/instruções/saídas e máscaras explícitas de
capacidade para comandos/eventos. O verificador rejeita loops, código
inalcançável, profundidades de pilha inconsistentes em branches, saídas não
declaradas e corrupção de checksum antes da execução. A VM pré-alocada rejeita
overflow aritmético e descarta toda saída preparada quando há falha.

Os programas recebem apenas campos inteiros copiados do evento e só podem
emitir registros públicos versionados admitidos por suas máscaras. Comandos de
moeda atravessam o mesmo gate atômico da sessão autoritativa usado pelos hooks
confiáveis. Não há opcodes para ponteiros brutos, handles nativos, arrays
centrais mutáveis, filesystem/rede nem iteração ilimitada. O builder KofScript
offline emite o artefato; runtimes Kof JVM e nativo reabrem e executam palavras
idênticas.

### Manifesto da extensão

Cada extensão declara:

```text
namespace and identity
engine/API/schema versions
dependencies
capabilities
server/client/shared/data role
content declarations
load order
save migrations
network schemas
provenance and hashes
```

As operações públicas das extensões são:

- Contribuição ao registro.
- Consultas somente leitura ao mundo.
- Buffers de comandos limitados.
- Inscrições em eventos tipados.
- Hooks de sistemas específicos por fase.
- Geração de mundo/encontros com seed.
- Extração de renderização/áudio/UI.
- Migrações de salvamento.
- Registro de codec de rede e esquema de replicação.

Os sistemas são executados na ordem das dependências, depois pela prioridade
declarada e, por fim, pelo ID com namespace. Conflitos e falhas de capacidade
fazem o sistema falhar de forma segura, com diagnósticos.

O caminho G4 de módulos confiáveis não expõe callbacks arbitrários.
`BoundedTrustedModuleRegistry` vincula no máximo 32 IDs de hooks compilados
estaticamente e suas versões binárias a contribuições declaradas no manifesto,
tipos de eventos, fases e orçamentos de comandos/eventos.
`BoundedTrustedHookRuntime` aceita somente módulo selado cujos checksums de
extensão/módulo correspondam a uma geração publicada, despacha eventos tipados
de início de sessão, conexão de jogador, derrota de inimigo, coleta de loot e
publicação do editor em ordem monotônica de sequência/fase, e verifica toda
capacidade por hook/global antes da emissão. Implementações estáticas
registradas produzem eventos limitados de auditoria/boas-vindas/recompensa/
publicação; a sessão autoritativa consome o comando de concessão de moeda
exatamente uma vez após validar overflow agregado. Hooks nunca recebem acesso
mutável ao núcleo.

## 6. Pipeline de conteúdo e assets

```text
editable sources
      ↓
Kof kooker and validators
      ↓
staged package
      ↓
checksums, identity, dependency and schema validation
      ↓
atomic publication
      ↓
server/client admission
```

Os pacotes contêm:

- Magic e versão do formato.
- Versões do mecanismo, das ferramentas e do conteúdo.
- IDs estáveis com namespace.
- Endianness explícito.
- Deslocamentos e comprimentos de chunks limitados.
- Hashes das dependências.
- Convenção de coordenadas/unidades.
- Assinaturas opcionais.
- Recibos de proveniência.

### Fontes de autoria aceitas

O kooker de arquivos aceita estas fontes de autoria, além do subconjunto
canônico de glTF indexado. Elas são **fontes de entrada offline**; somente os
resultados canônicos entram em pacotes e adaptadores de runtime:

| Fonte | Contrato limitado implementado | Resultado canônico |
|---|---|---|
| Dust3D `.ds3` + `.glb` exportado | Validar estruturalmente um arquivo sem ZIP64/criptografia de até 1 MiB com `model.json` limitado; validar uma primitiva indexada de triângulos, accessor UV float VEC2 e atributos pareados de skin com pesos float quando houver skin | Wire canônico de geometria, colisão criada e checksums de fonte/material |
| LibreSprite `.ase` / `.aseprite` | Até 8 MiB, 64 frames/layers, frames RGBA 256×256 e 262.144 pixels de atlas; cels raw/zlib, layers normais, tags, slices, paleta, user data e perfil de cor; rejeitar chunks/modos desconhecidos | Atlas PNG RGBA determinístico, durações dos frames e checksum de metadados |
| MagicaVoxel `.vox` | Versões 150–200, até oito modelos e 20 voxels; `PACK`, `SIZE`, `XYZI`, `RGBA`, `nTRN`, `nGRP`, `nSHP` e `LAYR`; rejeitar qualquer outro chunk | Geometria/colisão determinística de cubos, checksum da paleta e contagem de nós da cena |
| `.map` no estilo Quake | Subconjunto ASCII em grade inteira de entidade/propriedade e planos de brushes convexos; até 8.192 tokens, 64 entidades, 512 propriedades, 16 planos por brush e 256 vértices/triângulos de saída | Geometria/colisão canônica triangulada, mais checksums de entidade, material e visibilidade |
| Blockbench `.bbmodel` | JSON do formato 5.0 exato, de até 1 MiB; outliner de personagem somente com cubos, com no máximo 64 ossos UUID, 128 cuboides, 32 clips, 512 keyframes e profundidade 16; valores de posição/rotação/escala limitados a ±100.000 e normalizados em milésimos, clips de até 600 segundos e interpolação `linear`/`step`; rejeitar UUIDs duplicados/desconhecidos, Molang, efeitos e interpolação incompatível | `KCHR` v1 little-endian reaberto, com cuboides em ponto fixo, hierarquia/clips vinculados por UUID e checksums de fonte/personagem/ossos/animação/canônico; pixels de textura e dados UV/material por face ficam fora do `KCHR` v1 |
| PNG `.png` | Até 1 MiB, 64 chunks e 256×256 pixels; tipos de cor 0/2/3/4/6 de 8 bits sem entrelaçamento, `IDAT` consecutivo, zlib, filtros 0–4, `PLTE`, `tRNS` e `tEXt` validado; verificar CRC/Adler e rejeitar Adam7, APNG, outras profundidades e qualquer outro chunk auxiliar/desconhecido | PNG RGBA8 determinístico, sem entrelaçamento e reaberto, mais checksums de fonte, pixels decodificados, metadados e canônico |
| WAVE PCM `.wav` | RIFF/WAVE de até 2 MiB e 32 chunks; `fmt ` PCM exato de 16 bytes com tag `0x0001`, mono/estéreo, 8–96 kHz, amostras unsigned de 8 bits ou signed little-endian de 16 bits, no máximo 30 segundos e 1 MiB de PCM canônico; admitir e remover `JUNK`, `PAD ` e `LIST/INFO`, exigir padding ímpar zero e rejeitar RF64, extensível/float/comprimido, cues, loops e qualquer outro chunk | WAVE PCM16 determinístico e reaberto, com checksums de fonte, amostras normalizadas, metadados removidos e canônico |
| OGG Vorbis `.ogg` | Páginas Ogg de até 16 MiB em um único stream lógico serial, no máximo 1.048.576 páginas e 57.600.000 frames de amostras decodificados; exigir versão 0, sequência/continuação/BOS/EOS monotônicas, CRCs de página válidos, cabeçalhos Vorbis de identificação/comentário/setup, 8–96 kHz e 1–8 canais; aceitar comentários opcionais `LOOPSTART`, `LOOPEND` ou `LOOPLENGTH` somente quando o intervalo resultante de frames for válido; rejeitar páginas truncadas/malformadas, streams não Vorbis, erros de CRC/sequência/cabeçalho e limites de loop fora da faixa | Páginas OGG preservadas byte a byte, mais checksums/contagens da fonte, payload comprimido, metadados Vorbis, canônico, frames decodificados e limites de loop |

Regras canônicas de entrada:

- Manter o arquivo-fonte original e o recibo da ferramenta/versão; nunca
  serializar em um pacote o layout de memória privado de um editor.
- Normalizar coordenadas, escala, winding, normais, origem das UVs, taxa de
  quadros e semântica de materiais/cores antes da publicação.
- Usar IDs estáveis de assets com namespace e preservar os mapeamentos da fonte
  para a saída.
- Preferir GLB para intercâmbio 3D e PNG mais metadados para intercâmbio de
  sprites; OBJ/FBX ou outras exportações são entradas de conversão alternativas,
  não contratos de runtime.
- Preservar as páginas OGG admitidas byte a byte como payload comprimido
  canônico; o adaptador nativo pré-decodifica esse payload antes de buscar ou
  fazer loop por frame de amostra.
- Validar contagens, dimensões, índices, referências de paleta, tamanhos de
  imagem, durações de animação, valores numéricos finitos e memória decodificada
  antes do staging.
- Uma conversão malsucedida ou não suportada mantém o pacote válido anterior.

Dust3D é um projeto externo de autoria licenciado sob MIT. LibreSprite é GPLv2 e
deve permanecer uma ferramenta externa ou uma entrada de formato implementada
de forma independente; não incorpore código do LibreSprite ao KOOKIE.
MagicaVoxel é freeware proprietário; não empacote nem redistribua seu
aplicativo. Ler o formato `.vox` documentado e aceitar arquivos `.vox`
fornecidos pelo usuário é algo separado de empacotar a ferramenta. [O
aplicativo Blockbench é GPL-3.0-or-later](https://github.com/JannisX11/blockbench/blob/e2ede0809ee6bc91f374ac7e00d34cffbdf86a14/LICENSE.MD);
o KOOKIE não o inclui nem copia sua implementação. O leitor independente tem
como alvo o
[codec de projeto 5.0 upstream](https://github.com/JannisX11/blockbench/blob/e2ede0809ee6bc91f374ac7e00d34cffbdf86a14/js/formats/bbmodel.js)
e aceita somente arquivos-fonte fornecidos pelo usuário. Registre todos os
avisos de fonte/ferramenta na proveniência do pacote.

O leitor independente segue a
[Recomendação PNG Terceira Edição do W3C](https://www.w3.org/TR/png-3/) para o
subconjunto estático admitido. Ele preserva os valores das amostras sem
conversão de gamma; perfis de cor e outros chunks auxiliares semânticos são
rejeitados, portanto a política de materiais deve declarar explicitamente a
interpretação do espaço de cor no runtime.

O leitor WAVE implementa de forma independente a tag PCM limitada `0x0001`
registrada pela [RFC 2361](https://www.rfc-editor.org/rfc/rfc2361) e o modelo de
carregamento RIFF/WAVE documentado por
[SDL_LoadWAV](https://wiki.libsdl.org/SDL3/SDL_LoadWAV). Ele emite PCM16
estático; streaming e decodificação comprimida ficam fora deste contrato.

O leitor OGG valida o envelope limitado de páginas/pacotes Ogg e os cabeçalhos
Vorbis de identificação, comentário e setup. Ele deriva o limite de frames
decodificados dos granules das páginas e leva comentários opcionais de loop em
frames para o resultado canônico; o backend `stb_vorbis` fixado do SDL_mixer
faz a decodificação nativa real.

O kooker é responsável pela semântica de cenas, colisões, gameplay e pacotes.
Bibliotecas nativas de imagem, fontes e áudio fornecem apenas mecanismos
restritos de decodificação.

A publicação é transacional: preparar, validar, publicar ou manter o pacote
válido anterior. As revisões de geometria, colisão, navegação e replicação devem
ser publicadas juntas.

`scripts/kooker.sh` expõe `cook`, `package`, `inspect-package` e
`validate-package` por uma CLI JVM de desenvolvimento. Os arquivos Linux também
contêm um runner `kooker` nativo para o mesmo caminho Kof de `cook`; as
operações de pacote continuam exclusivas da JVM. O envelope `.kpkg` armazena
cabeçalhos little-endian explícitos, caminhos lógicos limitados e payloads de
chunks.
Seu leitor rejeita traversal, caminhos/IDs duplicados, sobreposição, bytes fora
de alcance, hash divergente e registros corrompidos.
`BoundedExternalPackageRuntime` monta candidatos de pacote e registros de
extensões/definições/hooks e só os troca após validação completa; reload com
falha preserva pacote, registros e geração ativos.

`BoundedKutterWorkspace` aplica transações verificadas por revisão de
mundo/entidade/arma/loot a um conjunto atômico de produtos de
geometria/colisão/navegação/render. A tela Kutter expõe toggles de inspeção,
mutações pelo console, play-in-editor e histórico limitado de 16 operações de
undo/redo. O adaptador nativo mantém a cena CPU ativa separada enquanto prepara
uma candidata, aguarda a conclusão síncrona da fence de upload antes de
reutilizar o buffer GPU persistente e então ativa no limite de frame. O
coordenador Kof mantém identidades de gerações referenciadas e só permite
aposentadoria depois que referências e fence são liberadas. Esse contrato cobre
produtos validados de cena; não é hot reload arbitrário de código, shader ou
plugin.

### Reforço adicional da entrada

Os parsers implementados já fornecem checksums limitados de fonte/resultado,
produtos canônicos, validação de reabertura de GLB/PNG/WAV, diagnósticos
determinísticos e publicação atômica. Alvos restantes para robustez de produção
incluem:

1. **Recibos de origem:** registrar caminho da fonte, SHA-256, ferramenta/versão, opções,
   hashes das dependências, convenção de coordenadas e hashes das saídas geradas.
   Os recibos identificam bytes e configurações; eles não comprovam a correção
   artística ou de runtime.
2. **Registro canônico de importação:** todo importador emite o mesmo registro
   limitado: identidade da fonte, ID estável do asset, artefatos de saída, avisos,
   limites, dependências, transformação de coordenadas e resultado da validação.
3. **Vínculos estáveis:** preservar IDs de quadros, IDs de camadas/tags, IDs de
   nós/materiais e mapeamentos da fonte para a saída entre renomeações,
   reordenações e reexportações. Nunca vincular gameplay ou animação à posição
   em um array.
4. **Validação de reabertura:** após o cooking, reabrir GLB, `KCHR`, PNG/WAV,
   metadados de atlas e produtos de colisão gerados pelos leitores de runtime.
   Um processo de exportação concluído com sucesso não é prova suficiente.
5. **Conjuntos atômicos de produtos:** malha, materiais, texturas, animação,
   colisão, navegação e metadados de replicação são publicados como uma única
   revisão. Rejeitar a combinação de produtos antigos e novos.
6. **Planos de conversão em modo de simulação:** mostrar arquivos aceitos, IDs
   de saída, avisos, memória decodificada estimada e ferramentas externas antes
   da mutação. A conversão externa é uma etapa explícita de build/ferramenta,
   nunca uma execução oculta em runtime.
7. **Tarefas limitadas:** as importações têm limites de tamanho de entrada,
   memória decodificada, quantidade de saídas, recursão e cancelamento. Falhas
   parciais mantêm diagnósticos por fonte e nunca publicam artefatos incompletos.
8. **Normalização determinística:** a mesma fonte, versão da ferramenta, opções e
   conjunto de dependências produzem a mesma saída canônica ou um diagnóstico
   explícito de não determinismo.
9. **Gerações de cache:** malhas derivadas, atlas, colisão e navegação são
   indexados pela identidade da fonte/dependência/revisão. Os leitores mantêm as
   gerações antigas até que o limite do quadro/sessão as aposente.
10. **Conjunto de fixtures do corpus:** manter fixtures válidos, malformados,
    grandes demais, não suportados e de ida e volta, pequenos, para cada formato
    de entrada. Testar o comportamento semântico, os limites e a rejeição de
    publicações obsoletas, não apenas a aceitação pelo parser.

Esses contratos são expressos como comportamento pertencente ao KOOKIE, com
limites explícitos e testáveis, sem outro modelo de responsabilidade de runtime.


## 7. Persistência e replay

Os salvamentos pertencem ao servidor e contêm seções semânticas versionadas:

- Personagem e progressão.
- Instâncias e propriedade de itens.
- Persistência do mundo.
- Estado de missões e encontros.
- Fluxos de RNG explícitos quando necessário.
- Identidades do engine/conteúdo/extensão.

Regras:

- Criar um snapshot em um limite de tick definido.
- Preparar, validar, calcular checksum, descarregar e substituir atomicamente.
- Migrar esquemas, nunca slots ou ponteiros brutos.
- Rejeitar seções obrigatórias mais novas sem destruir o salvamento antigo.
- Salvar os resultados obtidos dos itens, não apenas o estado do RNG.

O replay armazena:

```text
engine/content/extension identities
initial snapshot and seed
tick commands
periodic authoritative checkpoints/state hashes
```

O replay re-simula a partir dos checkpoints. Timestamps de apresentação são insuficientes.

Restaurar um checkpoint anterior invalida as amostras de rewind do futuro
descartado; o próximo tick fixo inicia uma nova época do histórico de rewind.

## 8. Estrutura do repositório

```text
engines/KOOKIE/
  docs/
    ARCHITECTURE.md
    ENGINE_PLAN.md
    KOF_LANGUAGE.md
    KOF_EDITOR.md
    ...

  src/
    core/          IDs, storage, math, clock, commands, events, RNG
    platform/      Kof extern declarations and checked wrappers
    session/       server/client roles, admission, snapshots, prediction
    net/           messages, codecs, channels, sequence/ack state
    world/         entities, spatial queries, levels, collision
    gameplay/      movement, weapons, damage, AI, encounters
    arpg/          items, stats, loot, skills, progression
    content/       schemas, validation, packages, migrations
    extensions/    manifests, registries, capabilities, public adapters
    render/        extraction, culling, sorting, batching, passes
    animation/     clips, pose state, interpolation
    audio/         voice policy, spatialization, event mapping
    ui/            HUD, menus, inventory, debug/editor views

  apps/
    player/        integrated server + client or LAN client
    server/        headless dedicated server
    kooker/        package validation and cooking
    kutter/        Kutter authoring tools
  probes/          focused compiler, ABI and session probes


  samples/         multiplayer sample games and content
  native/          indispensable ABI/library adaptation only
  shaders/         GPU shader sources and generated products
  content/         authored source assets and definitions
```

A coleção atual de código-fonte do Kof significa que estes são, primeiro,
limites lógicos de propriedade. A raiz da aplicação compõe os módulos necessários. Não há um
service locator genérico nem uma ABI pública de plugin dinâmico no estágio inicial.

## 9. Regras de dependência

```text
core
  ↓
content contracts
  ↓
world/collision
  ↓
gameplay
  ↓
arpg

core + read-only snapshots/events
  ├── render
  ├── audio
  ├── animation
  └── ui

content + world queries
  ├── kooker
  ├── editor/kutter
  └── extensions

platform/native
  └── mechanisms only
```

Regras obrigatórias:

1. Um único mundo autoritativo do servidor.
2. Nenhum ECS estrangeiro ou segunda autoridade de gameplay.
3. Nenhuma mutação dos arrays autoritativos pelo renderer/cliente/editor.
4. Nenhum ponteiro bruto ou slot de runtime em salvamentos ou pacotes de rede.
5. Nenhum acesso de extensões ao armazenamento privado de componentes.
6. Nenhuma mutação por callback arbitrário durante a iteração da simulação.
7. Todas as mudanças estruturais são confirmadas em limites conhecidos.
8. Toda fila, pool, pacote e extensão tem comportamento de capacidade explícito.
9. Revisões obsoletas e manifestos incompatíveis falham de forma segura.
10. Plugins dinâmicos e scripts de runtime são etapas posteriores, não dependências de G0.

## 10. Etapas de implementação

### G0 — Viabilidade nativa e de sessão

Comprovar as correções do compilador/runtime nativo do Kof, a inicialização do SDL, o adaptador verificado,
o ciclo de vida real de GPU/áudio, o envelope de rede limitado e os codecs de loopback.

### G1 — Base de shooter autoritativo

Foram implementados IDs/arrays de componentes, tick autoritativo a 60 Hz,
comandos do cliente, admissão loopback de dois clientes, baselines de snapshot,
predição/reconciliação observável, contato cápsula/BVH de triângulos, uma
arma/inimigo, câmera e HUD semântico de vida/munição/foco/encounter. A arena
criada, os dados compartilhados de colisão e o staging SDL_GPU fixo fecham G1;
escala/soak sustentado permanece em G5.

### G2 — Fatia de boomer-shooter em LAN

Implementado: o transporte autenticado limitado executa host mais dois clientes
com movimento, inimigos contínuos hitscan/projétil/shotgun, dano/morte/recompensa
autoritativos, ciclo de vida e progressão do nível. Baselines de entrada por
destinatário, recuperação de reconexão com geração primeiro,
predição/reconciliação do cliente, colisão/geometria visual 3D das portas,
recuperação ordenada de feedback e espacialização estéreo pertencente ao Kof
completam o contrato G2.


### G3 — Fatia multiplayer de looter/ARPG

Implementado: instâncias de itens, inventário/equipamento, habilidades, status,
progressão, saves autoritativos por schema e estado replicado por destinatário.
`BoundedExtensionRegistry` sela manifestos versionados, dependências,
capacidades e contribuições com namespace, ordenação determinística por
carga/prioridade, diagnósticos de capacidade/conflito e checksums imutáveis.
`BoundedEnemyDefinitionRegistry` sela regras completas de combate,
comportamento, loot, progressão e moeda para elites/chefes; a sessão
autoritativa instancia o ator e todos os contratos de recompensa atomicamente a
partir dessas definições.
O probe externo do G3 encaminha os tipos de autoridade do jogador `7` e loot
mundial `8` por processos autenticados na mesma máquina com host e dois
clientes JVM e nativos, e então faz round trip da moeda, item gerado,
equipamento, skill e recompensa reivindicada pelo save de schema. Execução em
hosts físicos separados continua fora desta qualificação.


### G4 — Pipeline de criação e extensões

Gate limitado implementado: arquivos externos de pacote, manifestos de
extensão, implementações estáticas de hooks confiáveis, definições de inimigos
e produtos alinhados de geometria/colisão/navegação/replicação compartilham uma
identidade de compatibilidade verificada por revisão. Eventos tipados de
domínio, a entrada documentada de GLB/Dust3D/Aseprite/VOX/brush, a CLI de
arquivos, reload de pacote externo, workspace Kutter transacional, reload GPU
no limite de frame protegido por fence e transporte de oferta/resposta de
compatibilidade executam nos caminhos JVM/nativo aceitos. O handshake passou
com host e dois clientes em namespaces de rede Linux separados e pilhas IPv4
distintas. Transações obsoletas, inválidas ou incompatíveis preservam a geração
ativa. O exemplo multiplayer orientado por definições executa o hook publicado
de recompensa de elite após a morte autoritativa e aplica seu comando
exatamente uma vez. O editor web Kutter expõe o catálogo Rgsdev empacotado com
busca local e filtros por colisão/prontidão para runtime; props preservam
tokens limitados e metadados. GLBs modulares prontos para runtime e atribuídos
a props carregam na viewport WebGL e no passe 3D nativo, com fallback de proxy
de caixa. O renderer nativo usa as cores preset dos nós, não as texturas ou
materiais embutidos; parser e cache agregado limitam cada geometria a 32.768
vértices expandidos. O schema v4 do documento Kutter armazena o
`BoundedBehaviorProgram` limitado e validado; cartões web configuram Attack/
Chase contra alvos visíveis e o fallback obrigatório Investigate, instalando o
programa no runtime compartilhado de inimigos web. É autoria específica para
inimigos, não execução de behaviors JavaScript arbitrários. Compatibilidade
geral de formatos, reload arbitrário de código, editor de produção e
qualificação recente em três máquinas físicas ficam fora deste gate.

### G5 — Escala e lançamento

O gate Linux limitado concluído usa os mesmos módulos de passo fixo, colisão
criada por autoria, inimigos, projéteis e loot no servidor sem gráficos. A cena
de referência contém 192 vértices, 64 triângulos, 64 inimigos,
256 projéteis móveis, 512 itens, 24 luzes dinâmicas e 64 efeitos. Os orçamentos
móveis de IA/projéteis/itens continuam 16/64/128.

A amostra nativa focada mediu p50/p95/p99/máximo de simulação em
1,518/1,623/1,717/1,757 ms. Uma execução ritmada de 30 minutos mediu
108.000 ticks após 600 de aquecimento em 2,489/3,202/3,721/23,645 ms; o RSS
ficou em uma faixa de 128 KiB em 181 amostras e a assinatura de recursos
`520690` permaneceu estável. Um host autenticado na mesma máquina mais dois
clientes replicam o estado completo a cada tick, montam quatro chunks de forma
transacional, rejeitam estado obsoleto/adulterado e recuperam o cliente B na
geração 2.

O gate P0 do servidor agora mantém o benchmark direto do tick no contrato p95
existente e executa um perfil separado e limitado de 64 amostras para medir
relógio, colisão, IA, projéteis, itens e finalização. O perfil de fases é
diagnóstico e não substitui o gate de tempo do caminho direto. Os históricos de
autoridade e impactos de inimigos usam ring buffers de `head/count`, preservando
sequência monotônica e o último valor sem deslocar históricos completos ao
atingir a capacidade.

A fronteira SDL_GPU prepara 2.952 atributos de vértice como 984 instâncias de
triângulo em hardware em um draw. No dispositivo Vulkan 26.2.3 Intel Arrow
Lake registrado, 600 frames em 1920×1080 mediram p50/p95/p99/máximo de envio em
0,304/0,645/0,845/1,089 ms. O readback 320×240 retido tem SHA-256
`20b37c94927b04689071200346f1e98f3498ce6408697bae697535773f15f5d4`.

Publicação de save staged durável contra crash, migrações em várias etapas,
replay v3 vinculado à identidade e com checksum, guardas contra rollback na
reconexão e pacotes de árvore limpa assinados com Ed25519 encerram o contrato
de robustez de release. G5 está completo para essa carga Linux x86-64 limitada.
Transporte na mesma máquina, um alvo de hardware registrado e populações fixas
não comprovam desempenho WAN/em várias máquinas, multiplataforma ou em escala
arbitrária.

### G6 — Expansão

A qualificação Windows atual inclui pacotes PE/SDL reproduzíveis e assinados:
o perfil Kof SDL nativo liga o gameplay Kof alcançável ao SDL3/SDL_mixer, e o
perfil de apresentação liga Kof PE nativo ao adaptador SDL_GPU e empacota
produtos SPIR-V/DXIL. O smoke Wine isolado do runtime Kof SDL verifica
gameplay; o smoke visual da apresentação permanece dependente de GPU isolada
capaz de DRI3.

### G6 — Evolução do netcode

A camada de sessão combina as partes compatíveis de duas referências atuais:

- O [`d_net.h` atual do UZDoom](https://raw.githubusercontent.com/UZDoom/UZDoom/trunk/src/d_net.h)
  e seu [`d_net.cpp`](https://raw.githubusercontent.com/UZDoom/UZDoom/trunk/src/d_net.cpp)
  usam comandos em passo fixo, histórico limitado, ACKs de sequência e
  consistência, retransmissão, medição de latência e correção de predição.
- O [manual oficial de servidor do Hytale](https://support.hytale.com/hc/en-us/articles/45326769420827-Hytale-Server-Manual)
  documenta um servidor autenticado e autoritativo sobre QUIC/UDP. A superfície
  de pacotes tipados/adaptadores está descrita no
  [guia de listeners de pacotes](https://hytalemodding.dev/en/docs/guides/plugin/listening-to-packets).

O KOOKIE aplica o subconjunto portátil sem importar uma dependência QUIC:
o host continua autoritativo; o cliente envia até três inputs ordenados por
passo fixo e o último ACK de snapshot; o host retorna snapshots tipados e ACK
de input; frames obsoletos são rejeitados; e o transporte nativo fixa o
endereço autenticado do peer após a admissão. Interpolação de snapshots e
predição permanecem limitadas e determinísticas. A redundância de input cobre
perdas UDP comuns sem transformar snapshots em um stream bloqueante.

O servidor também retém uma janela histórica limitada de 12 ticks. O alcance
do hitscan é avaliado na posição do rewind derivada da latência confirmada, não
na distância não confiável enviada pelo cliente. A renderização do jogador
remoto usa atraso limitado de interpolação de seis ticks, e a predição expõe
métricas de contagem, média e maior correção.

O envelope UDP autenticado Linux/Windows permanece para preservar a
portabilidade dos pacotes. A separação de canais é inspirada em QUIC, não é
interoperabilidade QUIC. Ainda não há confidencialidade, relay, recuperação de
NAT simétrico ou proteção DDoS de produção.

O lote de qualificação de 2026-10-02 passou o gate de pacote/package-smoke
Linux assinado e o gate de artefato de apresentação PE/SDL nativo Windows
assinado com dependências de build temporariamente fixadas. Esses checks cobrem
somente integridade/ligação do pacote. D1 ainda exige arquivo pareado de árvore
limpa, smoke interativo fora do checkout e evidência de apresentação em
hardware-alvo Linux/Windows; consulte [Prontidão da release demo](DEMO_RELEASE.md).

## 11. Não objetivos explícitos

- Um engine de gameplay em C/Zig/Rust oculto atrás do Kof.
- Um único coordenador de runtime gigantesco.
- Um ECS estrangeiro substituindo a propriedade do Kof.
- Plugins nativos dinâmicos como sistema inicial de mods.
- Gameplay offline que contorne a replicação.
- Alegações de lockstep de ponto flutuante entre plataformas.
- Serialização de memória bruta.
- Callbacks de mods ilimitados ou service locators.
- Importação de código ou assets sem liberação de licença e proveniência.