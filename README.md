# TrophyPop

Pop-ups de troféu inspirados no PS5 para as conquistas da Steam, no Windows.

**Português** | [English](README.en.md)

[![Versão](https://img.shields.io/github/v/release/Hiroshi2909/TrophyPop?label=vers%C3%A3o)](https://github.com/Hiroshi2909/TrophyPop/releases/latest)
[![Build da release](https://img.shields.io/github/actions/workflow/status/Hiroshi2909/TrophyPop/release.yml?label=build%20da%20release)](https://github.com/Hiroshi2909/TrophyPop/actions/workflows/release.yml)
![Plataforma](https://img.shields.io/badge/plataforma-Windows%2010%20e%2011%20x64%20%C2%B7%20.NET%2010-512BD4)

![Pop-up de troféu de ouro](docs/popup-Gold.png)
![Pop-up de platina com brilho](docs/brilho-Platinum.png)

O TrophyPop fica perto do relógio do Windows, percebe qual jogo da Steam está aberto e mostra um pop-up quando você ganha uma conquista. Cada conquista vira Bronze, Prata ou Ouro conforme a raridade, e completar 100% do jogo rende a Platina.

- Para usar: [Requisitos](#requisitos) e [Como usar](#como-usar).
- Para avaliar o código: [Como funciona por dentro](#como-funciona-por-dentro) e [Estado do projeto](#estado-do-projeto).

## Requisitos

- Windows 10 ou 11 de 64 bits (x64). O `.exe` da release é publicado só para `win-x64`.
- Não precisa instalar o .NET: o executável já leva o runtime junto. Por isso o download tem cerca de 75 MB.
- Steam instalada e aberta no mesmo PC. O app descobre o jogo em execução pelo que a Steam anota no registro do Windows.
- Uma chave da API Web da Steam (gratuita) e o perfil com **Detalhes de jogos: Público**.
- Internet, para consultar a Steam.
- Para o clipe da Platina, o codificador H.264 da Media Foundation, que já vem no Windows 10 e 11. Nas edições "N" do Windows ele depende do Media Feature Pack.

## Como usar

1. Baixe o `TrophyPop.exe` na página de [Releases](https://github.com/Hiroshi2909/TrophyPop/releases/latest) deste repositório. Não precisa instalar nada.
2. Abra o arquivo. Um troféu aparece perto do relógio do Windows e a janela de configurações abre.
3. Crie sua chave da API em https://steamcommunity.com/dev/apikey (no domínio pode colocar `localhost`) e cole a chave no app.
4. Na Steam: Perfil › Editar perfil › Privacidade › **Detalhes de jogos: Público**.
5. Clique em **Testar conexão** e depois em **Salvar**.

Depois disso é só jogar. O app vê sozinho qual jogo da Steam está aberto.

> O executável não tem assinatura digital, então o Windows SmartScreen pode mostrar um aviso na primeira vez que você abrir. Veja [Estado do projeto](#estado-do-projeto).

### Perfil unificado (várias contas da Steam)

Se você tem conquistas e platinas divididas em mais de uma conta da Steam (por exemplo, uma conta antiga e uma conta nova), basta informar os SteamIDs ou links dos perfis separados por vírgula nas **Configurações** (ou clicar em **+ Conta logada agora**). O TrophyPop junta todos os seus jogos, troféus, platinas e capturas numa vitrine só, e detecta automaticamente qual conta está aberta na hora em que você estiver jogando.

Cada perfil vinculado precisa estar com **Detalhes de jogos: Público**.

### Outras opções das Configurações

- **Idioma dos nomes dos troféus**: português (Brasil ou Portugal), inglês ou espanhol (América Latina ou Espanha). Vale para os textos que vêm da Steam; a interface do app é em português.
- **Limites de Prata e Ouro**: a porcentagem de jogadores que define cada tipo.
- **Capturas**: ligar ou desligar o print dos troféus comuns e o clipe da Platina.
- **Iniciar junto com o Windows**.

## Capturas inspiradas no PS5 (prints e clipes de Platina)

Pensado para não lotar o seu SSD mesmo quando você tiver centenas de platinas:

- **Bronze, Prata e Ouro**: salva apenas um print leve (`.jpg`) no momento exato em que o pop-up está aberto na tela.
- **Platina**: grava um clipe curto em vídeo (`.mp4` em H.264, sem áudio) pegando a conquista final e a entrada da Platina. O gravador roda em um processo separado apenas durante os segundos da comemoração e sai da memória assim que o vídeo fecha.

Você pode ver os prints de cada conquista e assistir aos clipes de Platina direto na **Lista de troféus** (ou abrir a pasta `%APPDATA%\TrophyPop\capturas` pelo menu do ícone na bandeja). Cada jogo tem a sua subpasta.

As duas capturas podem ser desligadas nas Configurações. O que elas registram está em [Privacidade](#privacidade).

## Tipos de troféu

A Steam não tem tipos de troféu. Aqui o tipo vem da raridade (você pode mudar os limites):

| Troféu  | Quando                                       |
|---------|----------------------------------------------|
| Ouro    | menos de 7% dos jogadores têm a conquista    |
| Prata   | menos de 25%                                 |
| Bronze  | o resto                                      |
| Platina | quando você completa 100% das conquistas     |

Quando a conquista tem imagem própria, ela aparece no cartão com o selo do tipo no canto:

![Pop-up de troféu de prata com a imagem da conquista](docs/popup-Silver.png)

## Menu do ícone perto do relógio

A primeira linha do menu mostra o que o app está fazendo (aguardando um jogo, ou o jogo aberto e quantos troféus você já tem nele). Abaixo dela:

- **Lista de troféus**: seus jogos, troféus, prints e clipes de Platina, com filtros e ordenação. Também abre com dois cliques no ícone.
- **Pasta de capturas (prints e clipes)**: abre a pasta onde ficam salvos os `.jpg` e `.mp4`.
- **Personalizar (fundo, animação e som)**: abre o Estúdio.
- **Configurações da conta Steam**
- **Testar pop-up**: abre um submenu com os quatro tipos; cada item mostra um pop-up de exemplo daquele tipo.
- **Sair**

![Lista de troféus](docs/lista.png)

## Estúdio de personalização

Tudo com prévia ao vivo, numa "cena de jogo" escura, clara ou colorida para ver o contraste:

- **Fundo**: escuro (o padrão, inspirado no PS5), vidro, claro, cor sólida, degradê ou uma imagem sua (com opção de escurecer); opacidade, cantos arredondados, tamanho, sombra e cor da borda.
- **Animação**: entrada inspirada no PS5 (abre a partir do ícone), deslizando da borda, surgindo suave ou caindo e quicando; velocidade e tempo na tela; e o que a taça faz (pulo e balanço, brilho no metal, faíscas, luz atrás).
- **Som**: um som para cada tipo de troféu. Escolha entre 7 sons prontos (Plim, Arpejo, Sino, Cristal, Moeda, Fanfarra, Suave) ou um arquivo seu (mp3, wav, wma, m4a, aac), com volume e tom para cada um.
- **Texto e posição**: os textos do pop-up, mostrar ou não a raridade, a cor do texto e o canto da tela.

Ao salvar, o app já passa a usar as escolhas, sem reiniciar. O Estúdio roda como um programa separado e sai da memória por inteiro quando você fecha, então não pesa no jogo.

![Estúdio, aba Fundo](docs/estudio-fundo.png)
![Estúdio, aba Som](docs/estudio-som.png)

Estilo degradê:

![Estilo degradê](docs/estilo-degrade.png)

Estilo claro:

![Estilo claro](docs/estilo-claro.png)

## Feito para não pesar no jogo

- Parado, o app fica dormindo: só acorda quando a Steam abre ou fecha um jogo (o Windows avisa) e, com um jogo aberto, a cada 5 segundos, para fazer uma consulta pequena à Steam.
- Roda com prioridade abaixo do normal e no "modo de eficiência" do Windows. Em processadores com núcleos de eficiência, o Windows tende a deixá-lo nesses núcleos e os rápidos ficam para o jogo.
- O pop-up é desenhado pelo processador, num cartão pequeno e a no máximo 60 quadros por segundo, para não disputar a placa de vídeo com o jogo. A janela só existe enquanto o pop-up aparece.
- O gravador do clipe da Platina só liga no pop-up de Platina (ao completar 100% de um jogo ou num teste), num processo separado que fecha sozinho ao terminar o `.mp4`.
- Depois de cada pop-up ou janela fechada, o app devolve a memória sobrando ao Windows.
- Sons e código já vêm prontos desde a abertura do app, então nada é preparado na hora do troféu.

Medi com o app parado: cerca de 9 MB de memória e quase nada de processador.

## Dicas

- Jogue em **tela cheia sem bordas** (ou janela). Em tela cheia exclusiva, o Windows não deixa nada aparecer por cima do jogo.
- Para usar seu próprio som, escolha o arquivo na aba **Som** do Estúdio.
- O pop-up aparece alguns segundos depois de você ganhar a conquista, que é o tempo que a Steam leva para atualizar.
- Se algo der errado, veja `%APPDATA%\TrophyPop\erros.log`.

## Privacidade

O TrophyPop não tem servidor próprio, não coleta telemetria e não verifica atualizações. Roda com o seu usuário, sem pedir permissão de administrador.

**Com quem ele se conecta.** Só com a Steam:

- `api.steampowered.com`, por HTTPS: lista de jogos, conquistas, nome do perfil e raridade global. A chave da API e o SteamID vão na própria consulta, como a API da Steam exige.
- Os servidores de imagem da Steam (`cdn.akamai.steamstatic.com`, `media.steampowered.com` e os endereços de ícone que a API devolve): capas de jogos e ícones de conquistas.

**O que ele lê no PC.**

- No registro, a chave `HKCU\Software\Valve\Steam`: o jogo em execução (`RunningAppID`), a pasta da Steam (`SteamPath`) e a conta logada (`ActiveProcess\ActiveUser`).
- Na pasta `appcache\stats` da Steam, só o aviso do Windows de que o arquivo de estatísticas do jogo mudou. O conteúdo do arquivo não é aberto.
- A tela, no momento do pop-up: o print pega o monitor principal inteiro, e o clipe da Platina grava alguns segundos dele, sem áudio. O que estiver visível no monitor principal nessa hora entra na captura. As duas capturas podem ser desligadas nas Configurações.

**O que ele grava.** Tudo fica em `%APPDATA%\TrophyPop`, no seu PC, e nada disso é enviado para lugar nenhum:

| Item | Conteúdo |
|---|---|
| `config.json` | Suas configurações, incluindo a chave da API da Steam em texto puro. Não compartilhe esse arquivo. |
| `capturas\<id do jogo>\` | Os prints (`.jpg`) e o `Platina.mp4` de cada jogo. Os pop-ups de teste gravam em `capturas\teste\`. |
| `cache\` | Ícones de conquistas baixados da Steam. |
| `sons\` e `fundos\` | Cópias dos arquivos de som e imagem que você escolheu no Estúdio. |
| `erros.log` | Erros do app, para diagnóstico. |

Fora dessa pasta, o Estúdio grava uma imagem de exemplo em `%TEMP%\trophypop-exemplo.png` e, se você marcar **Iniciar junto com o Windows**, o app cria o valor `TrophyPop` em `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.

**Sobre o perfil público.** A opção **Detalhes de jogos: Público** é uma exigência da API da Steam e deixa seus jogos e conquistas visíveis para qualquer pessoa, não só para o TrophyPop.

**Para remover.** Desmarque **Iniciar junto com o Windows**, saia pelo menu do ícone e apague o `.exe` e a pasta `%APPDATA%\TrophyPop`. A chave da API pode ser revogada na mesma página da Steam em que foi criada.

## Como funciona por dentro

Um projeto só (`TrophyPop/TrophyPop.csproj`), em C# sobre WPF, com cerca de 4.800 linhas entre C# e XAML e nenhum `PackageReference`.

### Um executável, vários papéis

O `OnStartup` de `App.xaml.cs` decide o papel do processo pelo argumento recebido:

| Chamada | Papel |
|---|---|
| `TrophyPop.exe` | App residente: ícone na bandeja, tracker e fila de pop-ups. Instância única por mutex nomeado. |
| `--estudio` | O Estúdio, num processo com mutex próprio que termina ao fechar a janela. |
| `--gravar-clipe <arquivo> <segundos>` | O gravador do clipe da Platina. |
| `--teste` | App normal, mais um pop-up de exemplo de cada tipo. |
| `--demo` | Lista de troféus com dados fictícios, sem precisar de chave da API. |
| `--snapshot <pasta>` | Renderiza pop-ups, Estúdio e lista em PNG e sai. As imagens de `docs/` foram geradas assim. |

O Estúdio e o gravador são processos de vida curta de propósito: quando terminam, toda a memória deles volta ao Windows, sem depender do coletor de lixo do app que fica ligado durante o jogo.

A comunicação entre os processos não usa pipe nem socket:

- O Estúdio grava o `config.json` num arquivo temporário e troca de uma vez (`AppConfig.Save`). O app residente observa a pasta com `FileSystemWatcher` e recarrega depois de 400 ms sem novas gravações (`App.WatchConfig`).
- O gravador é parado por um `EventWaitHandle` nomeado, sinalizado quando o pop-up da Platina fecha.

### Tracker por eventos do Windows

`Tracker.cs` roda numa única thread de prioridade abaixo do normal, bloqueada em `WaitHandle.WaitAny` sobre três sinais: parar, acordar e "o registro mudou".

- `SteamLocal.cs` arma `RegNotifyChangeKeyValue` (advapi32) na chave da Steam. Sem jogo aberto não há consulta periódica nenhuma; o tempo limite de 60 segundos da espera é só uma garantia.
- Com um jogo aberto, a thread consulta `GetPlayerAchievements` a cada 5 segundos (configurável no `config.json`) e compara com o estado em memória. Um `FileSystemWatcher` no arquivo `UserGameStats_*_<appid>.bin` da Steam adianta a próxima consulta quando a Steam regrava as estatísticas.
- Ao fechar o jogo, espera 4 segundos e faz uma última consulta, para não perder a conquista feita logo antes de sair.
- Conquistas resetadas voltam ao estado de não conquistadas, e a Platina é sinalizada quando a lista inteira fica marcada.

### API da Steam

`SteamApi.cs` usa só `HttpClient` e `System.Text.Json`, com conexão reaproveitada e respostas compactadas. São seis chamadas da API Web: `GetPlayerAchievements`, `GetSchemaForGame`, `GetGlobalAchievementPercentagesForApp`, `GetOwnedGames`, `GetPlayerSummaries` e `ResolveVanityURL`.

No perfil unificado, as contas são consultadas em paralelo e juntadas: o tempo de jogo é somado e, para cada conquista, vale a data de desbloqueio mais antiga. Durante o jogo, o tracker consulta só a conta logada.

A interface `ITrophySource` (`Models.cs`) separa a Lista de troféus da origem dos dados. Ela tem duas implementações: `SteamApi` e a `DemoSource` de `Demo.cs`. A regra de raridade fica em `Grades.FromPercent`; sem porcentagem global, a conquista conta como Bronze.

### Overlay desenhado por software

- `PopupManager.cs` mantém uma fila e mostra um pop-up por vez.
- `PopupWindow` é uma janela WPF transparente e sempre no topo. `Native.MakeOverlay` acrescenta `WS_EX_LAYERED`, `WS_EX_TRANSPARENT`, `WS_EX_NOACTIVATE` e `WS_EX_TOOLWINDOW`: o clique atravessa a janela e ela não tira o foco do jogo.
- A janela usa `RenderMode.SoftwareOnly` e as animações têm `Timeline.SetDesiredFrameRate(60)`, para não competir pela placa de vídeo nem acompanhar monitores de 144 ou 240 Hz sem necessidade.
- Toda a arte é vetorial e está no código (`TrophyArt.cs`): quatro geometrias de taça, pincéis de metal, raios e faíscas. Não há arquivo de imagem nem de som no projeto, e o ícone da bandeja é renderizado na hora a partir da mesma geometria.
- O "giro" da taça em `TrophyIcon.xaml.cs` é simulado com quadros-chave de `ScaleX` que cruzam o zero e um sombreado que se desloca, sem 3D de verdade.
- `TrophyCard` é o mesmo controle no pop-up real e na prévia do Estúdio, então o que se vê no Estúdio é o que aparece no jogo.

### Gravação H.264 via Media Foundation

Tudo em `MediaCapture.cs`:

- O print usa `Graphics.CopyFromScreen` e o codificador JPEG do GDI+.
- O clipe usa o Sink Writer da Media Foundation sem biblioteca intermediária: P/Invoke em `mfplat.dll` e `mfreadwrite.dll`, e as interfaces COM `IMFSinkWriter`, `IMFSample`, `IMFMediaBuffer` e `IMFAttributes` declaradas à mão com `[ComImport]`.
- Cada quadro é capturado por GDI, reduzido para caber em 1280×720 e copiado em RGB32, de baixo para cima, para um `IMFMediaBuffer` com `Buffer.MemoryCopy` num bloco `unsafe`. É o motivo de o projeto ter `AllowUnsafeBlocks`.
- São 24 quadros por segundo, com duração limitada a 30 segundos. O vídeo é escrito num arquivo temporário e renomeado ao final.
- `PopupManager` inicia o gravador no troféu que antecede a Platina e sinaliza a parada quando o pop-up dela fecha.

### Síntese de som

`SoundService.cs` não carrega nenhum arquivo de áudio. Cada um dos 7 sons é uma receita de notas e harmônicos com decaimentos diferentes. A síntese soma senoides a 44,1 kHz, em 16 bits mono, e escreve o cabeçalho WAV em memória para tocar com `System.Media.SoundPlayer`. Os sons são gerados na abertura do app e guardados por combinação de som, tom e volume. Arquivos do usuário tocam pelo `MediaPlayer` do WPF, que é descartado depois.

### Memória e prioridade

- `Native.SetBackgroundMode` (em `TrophyArt.cs`) coloca o processo em prioridade abaixo do normal e liga o EcoQoS com `SetProcessInformation`. A prioridade volta ao normal só enquanto um pop-up está na tela.
- `Native.TrimMemory` força uma coleta com compactação e chama `EmptyWorkingSet` 4 segundos depois de o último pop-up ou janela fechar.
- No `csproj`: `PublishReadyToRun`, coleta de lixo sem thread em segundo plano, `System.GC.ConserveMemory` e `System.GC.RetainVM=false`.
- Erros não tratados da interface vão para o `erros.log` e o app continua rodando. Falhas de captura são ignoradas em silêncio, para nunca interromper o jogo.

### Sem dependências de terceiros

O app usa só o .NET 10 (WPF, e Windows Forms apenas para o ícone da bandeja) e APIs do Windows por P/Invoke: `user32`, `gdi32`, `kernel32`, `psapi`, `advapi32`, `mfplat` e `mfreadwrite`.

### Mapa dos arquivos

Todos em `TrophyPop/`:

| Arquivo | O que faz |
|---|---|
| `App.xaml.cs` | Ponto de entrada: escolhe o papel, cria o ícone da bandeja, recarrega a configuração e agenda a devolução de memória. |
| `Tracker.cs` | Thread que acompanha o jogo aberto e detecta conquistas novas. |
| `SteamLocal.cs` | Leitura do registro da Steam e aviso de mudança. |
| `SteamApi.cs` | Cliente da API Web da Steam e junção de várias contas. |
| `Models.cs` | Tipos de dados, `ITrophySource` e a regra de raridade (`Grades`). |
| `PopupManager.cs` | Fila de pop-ups, som e disparo da gravação. |
| `PopupWindow.xaml(.cs)` | Janela de overlay e momento do print. |
| `TrophyCard.xaml(.cs)` | O cartão: visual, entrada e saída. |
| `TrophyIcon.xaml(.cs)` | A taça e a coreografia de cada tipo. |
| `TrophyArt.cs` | Geometrias, pincéis, ícone da bandeja e a classe `Native` (janela, prioridade e memória). |
| `MediaCapture.cs` | Print em JPEG e gravação H.264. |
| `MediaViewerWindow.cs` | Visualizador de prints e clipes. |
| `SoundService.cs` | Síntese e reprodução dos sons. |
| `AppConfig.cs` | Configuração em JSON e início com o Windows. |
| `ImageCache.cs` | Cache em disco dos ícones de conquista. |
| `SettingsWindow`, `StudioWindow`, `TrophyListWindow`, `ColorPick.cs` | Configurações, Estúdio, Lista de troféus e o seletor de cor. |
| `Demo.cs` | Dados de exemplo, modo `--demo` e gerador de imagens `--snapshot`. |

### Release

`.github/workflows/release.yml` roda a cada tag `v*`: compila em `windows-latest` com o .NET 10, publica um único `.exe` autocontido para `win-x64` e anexa o arquivo à release. A action de publicação da release é a única peça de terceiros, e ela está na esteira, não no app. O `.exe` da v3 foi gerado por esse workflow.

## Compilar

Precisa do [.NET 10 SDK](https://dotnet.microsoft.com/download). O código fica na pasta `TrophyPop/` (C# / WPF).

```
dotnet publish TrophyPop -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -o TrophyPop-pronto
```

O `.exe` sai em `TrophyPop-pronto/`.

Para olhar o app sem configurar nada, `TrophyPop.exe --demo` abre a Lista de troféus com dados fictícios e `TrophyPop.exe --teste` mostra um pop-up de cada tipo.

## Estado do projeto

- **Sem testes automatizados ainda.** A verificação é manual, com os modos `--teste`, `--demo` e `--snapshot`. A regra de raridade, a junção de contas e a comparação de conquistas do tracker são os primeiros candidatos a teste de unidade.
- **Executável não assinado.** O `.exe` não tem assinatura digital, por isso o Windows SmartScreen pode mostrar um aviso na primeira execução. Quem preferir não rodar um binário sem assinatura pode compilar a partir do código, como descrito em [Compilar](#compilar).
- **Sem licença definida.** Ainda não há arquivo `LICENSE`. Até haver, o código pode ser lido aqui, mas valem os direitos autorais padrão.
- **Esteira só de release.** O workflow compila e publica quando uma tag é criada; não há build a cada push.
- **Interface só em português.** O idioma dos nomes dos troféus pode ser trocado, mas os textos do app não.
- **Só o monitor principal.** O pop-up e as capturas usam o monitor principal.
- **Tela cheia exclusiva.** O pop-up não aparece por cima de jogos nesse modo; use tela cheia sem bordas.
- **Capturas de tela deste README.** São da v2. Na v3, cada tipo de troféu ganhou um formato próprio de taça.

---

Projeto de fã, sem ligação com a Sony ou a Valve. A taça e os sons são originais deste projeto. PlayStation e PS5 são marcas da Sony Interactive Entertainment; Steam é marca da Valve Corporation.
