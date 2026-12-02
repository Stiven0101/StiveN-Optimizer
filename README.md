<div align="center">

# ⚡ StiveN Optimizer

**Windows mais leve para jogos: ajustes, memória, inicialização e sensores, tudo em um só lugar.**

[![Última versão](https://img.shields.io/github/v/release/Stiven0101/StiveN-Optimizer?label=vers%C3%A3o&color=00aaff)](https://github.com/Stiven0101/StiveN-Optimizer/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Stiven0101/StiveN-Optimizer/total?label=downloads&color=46c86e)](https://github.com/Stiven0101/StiveN-Optimizer/releases)
![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d6)

### [⬇️ Baixar a versão mais recente](https://github.com/Stiven0101/StiveN-Optimizer/releases/latest/download/StiveN-Optimizer.exe)

</div>

---

## 📋 Índice

- [O que é](#-o-que-é)
- [Por que usar](#-por-que-usar)
- [Download e primeira execução](#-download-e-primeira-execução)
- [Abas e funções](#-abas-e-funções)
  - [Otimizar](#-otimizar)
  - [Memória](#-memória)
  - [Inicialização](#-inicialização)
  - [Meu PC](#-meu-pc)
  - [Sensores](#-sensores)
  - [Armazenamento](#-armazenamento)
  - [Sobreposição no jogo](#-sobreposição-no-jogo)
  - [Assistente da primeira abertura](#-assistente-da-primeira-abertura)
- [Segurança: como desfazer tudo](#️-segurança-como-desfazer-tudo)
- [O que o programa NÃO faz](#-o-que-o-programa-não-faz)
- [Atualizações automáticas](#-atualizações-automáticas)
- [Avisos e notificações](#-avisos-e-notificações)
- [Requisitos](#-requisitos)
- [Perguntas frequentes](#-perguntas-frequentes)
- [Como remover](#️-como-remover)
- [Privacidade](#-privacidade)

---

## 💡 O que é

O **StiveN Optimizer** é um programa gratuito e leve para Windows 10 e 11 que reúne, em uma única janela, os ajustes mais úteis para quem joga:

- aplica otimizações do Windows e da placa de vídeo com **um clique**, sempre com **backup e ponto de restauração** antes;
- limpa a **memória em espera** (standby list) automaticamente, o que ajuda contra travadinhas em jogos;
- mostra **o que abre com o Windows** e diz o que é pesado, o que é opcional e o que vale manter;
- confere o seu PC (memória no XMP, dual channel, Resizable BAR, driver, monitores, saúde dos discos);
- mostra **sensores ao vivo** (processador, memória, placa de vídeo, discos, rede).

É um único arquivo `.exe`, **sem instalação**, sem anúncios e sem nada escondido.

---

## 🎯 Por que usar

| | |
|---|---|
| ✅ **Seguro** | Cria um ponto de restauração do Windows e guarda os valores originais antes de mudar qualquer coisa. O botão **"Reverter tudo"** desfaz tudo. |
| ✅ **Transparente** | Cada opção tem um ícone **(i)** explicando o que faz. Tudo fica registrado com data e hora em `log.txt`. |
| ✅ **Inteligente** | Detecta a sua placa de vídeo (NVIDIA ou AMD), se o PC é notebook e se é Windows 10 ou 11, e mostra só o que serve para o seu PC. |
| ✅ **Sem exagero** | Não desliga o Windows Defender, o SmartScreen nem o Windows Update, e não promete "turbo de internet". |
| ✅ **Sempre atualizado** | Atualiza sozinho pelo GitHub, conferindo se o arquivo chegou inteiro. |

---

## ⬇️ Download e primeira execução

1. Baixe o **[StiveN-Optimizer.exe](https://github.com/Stiven0101/StiveN-Optimizer/releases/latest/download/StiveN-Optimizer.exe)**. Ele também está na página de [Releases](https://github.com/Stiven0101/StiveN-Optimizer/releases/latest), em **Assets**.
2. Crie uma pasta só para ele (exemplo: `Documentos\StiveN Optimizer`) e coloque o `.exe` lá. O programa salva as configurações, o backup e o log nessa mesma pasta.
3. Dê dois cliques no `.exe`.

### "O Windows protegeu o computador"

O programa não tem assinatura digital, que é um certificado pago. Por isso o Windows mostra um aviso na primeira vez:

1. Clique em **Mais informações**.
2. Clique em **Executar assim mesmo**.
3. Clique em **Sim** no pedido de administrador.

> O programa precisa de **administrador** porque altera configurações do sistema, como o registro, os serviços e o plano de energia, e limpa a memória do Windows.

> ⚠️ **Baixe somente por este repositório.** Cópias de outros sites podem ter sido modificadas.

---

## 🧭 Abas e funções

A janela tem um **menu na lateral esquerda** com as cinco seções. O título e os botões principais de cada seção ficam no topo. No rodapé do menu aparecem a versão instalada e as opções de atualização.

### 🚀 Otimizar

No topo, um **anel com a porcentagem** de ajustes ativos, o último **ponto de restauração** e quanto as limpezas podem **liberar**.

Abaixo vêm os ajustes, em duas colunas (Windows e Placa de vídeo). Cada um tem o **nome**, o **(i)** com a explicação completa, uma **frase curta** e um **interruptor**:

- 🔵 **Ligado, sem texto embaixo:** já está ativo. Para desfazer, use "Reverter tudo".
- 🔵 **Ligado, com "vai aplicar":** será aplicado ao clicar em **Aplicar**. Os recomendados já vêm ligados.
- ⚪ **Desligado, com "recomendado":** ligue se quiser aplicar.
- 🔵 **Limpezas:** ligado = limpar; embaixo aparece quanto espaço dá para liberar.
- 🟠 **"· reiniciar" / "reinicie o PC":** o ajuste só vale depois de reiniciar.

Clique em **Aplicar N itens**, no canto superior direito. Uma barra mostra o progresso em **%**. No fim, um quadro mostra o que deu certo, o que falhou e o que precisa de reinício.

#### Windows

| Ajuste | O que faz |
|---|---|
| **Plano de energia "Desempenho máximo"** | Ativa o plano de energia mais forte do Windows. Em notebook vem desligado. |
| **Modo de Jogo + Game Bar sem gravação** | Dá prioridade ao jogo aberto e impede a Xbox Game Bar de gravar em segundo plano. |
| **Prioridade de CPU/GPU para jogos** | Faz o Windows dar mais processador e placa de vídeo aos jogos. |
| **Mouse sem aceleração** | O mouse anda sempre igual, o que deixa a mira consistente. Também desliga os atalhos das Teclas de Aderência e de Filtragem (Shift 5 vezes). |
| **Transparência e animações desligadas** | Interface mais leve e rápida. |
| **Telemetria do Windows desligada** | Para o envio de dados de uso para a Microsoft, **sem** mexer no Defender, no SmartScreen ou no Windows Update. |
| **Limpar arquivos temporários** | Apaga arquivos temporários com mais de 1 hora e pula os que estão em uso. |
| **Desligar apps em segundo plano** | Impede que apps da Microsoft Store fiquem rodando escondidos. |
| **Desligar a hibernação** | Apaga o `hiberfil.sys`, que ocupa vários GB. O "Suspender" continua funcionando. Em notebook vem desligado. |
| **Limpar arquivos antigos do Windows Update** | Remove downloads antigos do Windows Update e roda a limpeza oficial de componentes do Windows (DISM). Pode levar de 5 a 15 minutos. |

#### Placa de vídeo

| Ajuste | O que faz |
|---|---|
| **Agendamento de GPU por hardware (HAGS)** | A placa de vídeo organiza a própria fila de trabalho, o que pode reduzir a latência. |
| **Limpar cache de shaders** | Apaga os shaders salvos pelo DirectX e pelo driver (NVIDIA ou AMD). Bom depois de atualizar o driver. |
| **Jogos em "Alto desempenho"** | Você escolhe os `.exe` dos jogos, e o Windows passa a usar a placa de vídeo no modo de alto desempenho para eles. |
| **Desligar MPO (Multiplane Overlay)** | Pode resolver piscadas e travadinhas em jogos em tela cheia sem borda. |
| **Desligar telemetria da NVIDIA** *(só com NVIDIA)* | Desliga a coleta de dados do driver NVIDIA. |
| **Desligar telemetria da AMD** *(só com AMD)* | Desliga o "AMD User Experience Program". |

#### Guia do painel da placa de vídeo

O programa **não altera** as configurações do driver. Ele mostra uma tabela com os **valores recomendados** e um botão para abrir o painel, onde você ajusta à mão:

- **NVIDIA:** Painel de controle NVIDIA, com modo de baixa latência, gerenciamento de energia, filtragem de textura, cache de shaders, VSync e taxa de atualização.
- **AMD:** AMD Software: Adrenalin, com Anti-Lag, Chill, Boost, Image Sharpening, Enhanced Sync, VSync, filtragem de textura, cache de shaders e FreeSync.

#### Monitores

Confere se cada monitor está na **taxa de atualização máxima (Hz)**. Se não estiver, por exemplo um monitor de 144 Hz rodando a 60 Hz, mostra um botão para ajustar.

---

### 🧠 Memória

Limpa a **memória em espera** (standby list) do Windows. Ela pode crescer e causar travadinhas em alguns jogos.

No topo, uma **barra colorida da RAM** mostra quanto está em uso, em espera e livre, com os números grandes logo abaixo.

- **Limpeza automática:** limpa sozinho quando a memória em espera passa de um limite **e** a memória livre fica abaixo de outro. Os valores recomendados para a sua quantidade de RAM aparecem no **(i)**.
- **Limpar agora:** botão no canto superior direito, para limpar na hora.
- **Atalho global:** limpa de qualquer lugar, até dentro do jogo. O padrão é **Ctrl+Alt+P** e dá para trocar.
- **Timer de 0,5 ms:** deixa o "relógio" do Windows mais preciso enquanto o programa está aberto.
- **Iniciar com o Windows:** abre minimizado perto do relógio. Vem **ligado** a partir da primeira abertura, para a limpeza automática e os avisos funcionarem. Dá para desligar quando quiser.
- **Fechar no X** não encerra o programa: ele continua perto do relógio. Para sair, clique com o botão direito no ícone > **Sair**.
- **Sempre na frente:** mantém a janela por cima das outras.
- **Tema:** Windows (segue o tema claro ou escuro do Windows), Escuro ou Claro. O programa reabre sozinho para trocar.

> Se você usa o ISLC (Intelligent Standby List Cleaner), desinstale antes. Os dois fazem a mesma coisa.

---

### 🔌 Inicialização

Lista **tudo o que abre sozinho com o Windows**: programas, a pasta Inicializar, tarefas agendadas e apps da Microsoft Store (o Teams novo, por exemplo). Cada item recebe uma classificação:

| Classificação | Significado |
|---|---|
| 🔴 **Pesado** | Usa bastante memória ou processador em segundo plano. Vale desativar se você não usa o tempo todo. |
| 🟡 **Opcional** | Dá para desativar sem problema e abrir só quando precisar. |
| ⚪ **Desconhecido** | O programa não conhece. Passe o mouse para ver o comando e a origem. |
| 🟢 **Manter** | Recomendado deixar ligado (driver de áudio, antivírus etc.). |

- A coluna **"Abre sozinho?"** mostra **● Sim** ou **○ Não**.
- O botão **Desativar** / **Ativar** muda na hora. Nada é desinstalado.
- **Desativar os pesados** desliga todos os itens pesados de uma vez, com confirmação antes.
- Tudo vai para o backup, então o **"Reverter tudo"** também religa esses itens.

---

### 🖥️ Meu PC

- **Sistema:** processador, placa-mãe, memória RAM (quantidade, velocidade e pentes), placa de vídeo, Windows.
- **Verificação do PC**, com ✔ quando está certo e ⚠ quando há algo para corrigir. O **(i)** de cada linha explica como resolver:
  - memória rodando na velocidade certa (XMP/DOCP ligado);
  - memória em **dual channel**;
  - **Resizable BAR** ligado (placas NVIDIA);
  - driver de vídeo atualizado;
  - monitores na taxa máxima;
  - saúde dos discos (aviso de falha);
  - espaço livre no disco do Windows.
- **Discos:** uma tabela com cada disco: tipo, tamanho, **status** (Online/Offline), **saúde** (inclusive "FALHA prevista" pelo SMART), **vida restante** do SSD, **reposição disponível** (SSD NVMe) e **temperatura**. São as mesmas informações de Configurações > Armazenamento > Discos e volumes do Windows.
- **Placa de vídeo ao vivo** (NVIDIA): temperatura, uso, clock, memória e consumo.

---

### 📊 Sensores

Uma tabela ao vivo, parecida com a de programas de monitoramento:

- **Processador:** uso total e por núcleo, frequência.
- **Memória:** uso, em espera, livre.
- **Placa de vídeo** (NVIDIA): temperatura, uso, clocks, memória, consumo, ventoinha.
- **Discos:** atividade, leitura/escrita, temperatura (quando o disco informa).
- **Rede:** download e upload.
- Colunas de **atual, mínimo e máximo**, com botão para zerar.

#### Sensores avançados: temperatura do processador, consumo, tensões e ventoinhas

Na aba Sensores, clique em **Ativar sensores avançados**. O programa baixa do GitHub oficial o driver **PawnIO** (assinado, o mesmo usado pelo LibreHardwareMonitor e pelo FanControl), confere a assinatura digital e instala sem janela. Depois disso aparecem na tabela:

- a **temperatura do processador** (geral e por núcleo);
- o **consumo** (W) e os **clocks reais**;
- **tensões** e **ventoinhas** da placa-mãe (quando a placa informa).

Para tirar, use o mesmo botão: **Remover sensores avançados**. Ele desinstala o PawnIO, se foi o StiveN que instalou. As leituras são feitas pela biblioteca de código aberto [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) (MPL-2.0), embutida no programa. Os créditos ficam no link **Licenças**.

> ⚠️ **Jogos com anti-cheat:** o anti-cheat do **FACEIT** não abre com o PawnIO instalado. Por segurança, se você joga com anti-cheat (FACEIT, Valorant/Vanguard, Easy Anti-Cheat, BattlEye), clique em **Remover sensores avançados** antes de jogar, para evitar bloqueio ou risco de banimento. Depois é só ativar de novo.

---

### 💾 Armazenamento

Mostra **em segundos** o que ocupa espaço no disco:

- **Leitura rápida:** lê direto a tabela de arquivos do NTFS (MFT). Um disco com meio milhão de arquivos é lido em poucos segundos. Em discos que não são NTFS, usa a leitura normal.
- **Pastas:** árvore ordenada da maior para a menor, com barra de porcentagem, tamanho e número de arquivos.
- **Maiores arquivos:** os 1.000 maiores do disco.
- **Tipos de arquivo:** quanto cada extensão ocupa, em tamanho, porcentagem e quantidade.
- **Mapa do disco:** blocos coloridos, em que cada bloco é um arquivo, do tamanho do espaço que ocupa. Passe o mouse para ver o caminho; clique para achar na árvore.
- **Botão direito:** abrir no Explorer, copiar o caminho ou **enviar para a Lixeira**. Sempre pede confirmação, dá para recuperar pela Lixeira, e as pastas do Windows ficam protegidas.

---

### 🎮 Sobreposição no jogo

Mostra FPS, temperaturas e uso do PC num canto da tela, por cima do jogo, do jeito que você quiser:

| Modo | O que aparece |
|---|---|
| **Desligado** | Nada (é o padrão) |
| **Básico** | Só o FPS, pequeno e discreto |
| **Avançado** | FPS e 1% low, uso, temperatura e memória da placa de vídeo, uso e temperatura do processador, RAM em uso e em espera |
| **Personalizado** | Você liga item por item: FPS, 1% low, tempo de quadro, placa de vídeo, processador, RAM, memória em espera e hora, em linha única ou em lista |

- **Atalho** (padrão Ctrl+Alt+O, dá para trocar): muda o modo até dentro do jogo.
- **Aparência:** canto da tela, tamanho, fundo (de sem fundo a escuro) e cores de alerta, que ficam laranja ou vermelho quando o FPS cai ou a temperatura sobe. A aba tem uma **prévia ao vivo**.
- A **temperatura do processador** aparece quando os sensores avançados estão ligados e some sozinha quando eles são desligados.
- **Seguro com anti-cheat:** a sobreposição é uma janela transparente por cima do jogo, e o FPS vem dos eventos do próprio Windows (como o PresentMon). Ela **não entra no jogo**.
- Funciona com o jogo em **tela cheia sem borda** ou em **janela**. Em tela cheia exclusiva, o próprio jogo cobre a tela. O FPS funciona em jogos **DirectX 9 a 12**.

---

### 🧭 Assistente da primeira abertura

Na primeira vez que você abre o programa, um assistente analisa o PC (ajustes pendentes, programas pesados na inicialização, memória, Resizable BAR, discos…) e oferece aplicar o recomendado com um clique. Nada acontece sem você confirmar. Dá para **pular o assistente** a qualquer momento e abrir de novo pelo ícone perto do relógio, em **Assistente de otimização**.

---

## 🛡️ Segurança: como desfazer tudo

Antes de aplicar qualquer ajuste, o programa:

1. **Cria um ponto de restauração do Windows.** Se a Proteção do Sistema estiver desligada, ele pergunta se pode ligar. Se não conseguir criar o ponto, avisa e pergunta se você quer continuar.
2. **Salva os valores originais** de tudo que vai mudar no arquivo `backup.json`.
3. **Registra tudo** com data e hora em `log.txt`.

### Para desfazer

- **Aba Otimizar > Reverter tudo:** volta cada ajuste para o valor que estava antes. Reinicie o PC se o quadro de resultado pedir.
- **Se algo der muito errado:** no menu Iniciar, pesquise **"Criar um ponto de restauração"**, abra **Restauração do Sistema** e escolha o ponto **"StiveN Optimizer"**.

> ❗ **Não apague o `backup.json`.** Sem ele, o "Reverter tudo" não sabe para quais valores voltar.

> As limpezas (temporários, cache de shaders, arquivos de atualização) não têm como ser desfeitas, mas não fazem mal: o Windows e os jogos recriam esses arquivos quando precisam.

---

## 🚫 O que o programa NÃO faz

Por decisão de projeto, o StiveN Optimizer **nunca**:

- ❌ desliga o **Windows Defender**, o **SmartScreen** ou o **Windows Update**;
- ❌ desliga proteções de segurança do Windows (como a Integridade da Memória/VBS);
- ❌ altera as configurações do driver da NVIDIA ou da AMD (só mostra os valores recomendados);
- ❌ faz overclock;
- ❌ promete "turbo de internet" ou "VPN de ping";
- ❌ instala drivers, serviços ou programas por conta própria (o único driver, o PawnIO dos sensores avançados, só é instalado se você ativar, e sai no mesmo botão);
- ❌ mostra anúncios ou coleta dados.

---

## 🔄 Atualizações automáticas

- Ao abrir e a cada 6 horas, o programa confere no GitHub se há versão nova.
- Se houver, ele **baixa só deste repositório**, confere a impressão digital do arquivo (SHA-256) para garantir que chegou inteiro, troca o programa e reabre sozinho, com um aviso perto do relógio.
- Suas configurações, o `backup.json` e o `log.txt` continuam.
- No rodapé do menu lateral:
  - a **versão instalada**;
  - **Atualizar sozinho:** desligue se preferir que ele só avise;
  - **Procurar atualização:** confere na hora.

---

## 🔔 Avisos e notificações

- **Bolinha vermelha no menu lateral:** indica que há algo importante para fazer naquela seção:
  - **Otimizar:** um ajuste importante não está aplicado;
  - **Memória:** a limpeza automática está desligada;
  - **Inicialização:** algum programa pesado abre com o Windows.
- **Ao ligar o PC:** se faltar algum ajuste importante, ou se uma atualização do Windows tiver desfeito algum ajuste, o programa avisa **uma única vez** perto do relógio. Ele não repete o aviso.

---

## 💻 Requisitos

- **Windows 10 ou Windows 11**, 64 bits.
- **.NET Framework 4**, que já vem no Windows 10 e 11.
- Permissão de **administrador**.
- Internet só para as atualizações (opcional).

Funciona em PCs e notebooks, com placa de vídeo NVIDIA, AMD ou integrada. O programa mostra só as opções que servem para o seu hardware.

---

## ❓ Perguntas frequentes

<details>
<summary><b>O antivírus reclamou. É vírus?</b></summary>

Não. Alguns antivírus desconfiam de programas que **pedem administrador**, **mexem no registro e na memória do Windows** e **não têm assinatura digital**, que é exatamente o caso deste programa. Isso gera um alerta "genérico" (falso positivo). Baixe sempre por este repositório. Se o seu antivírus bloquear, a decisão de liberar é sua.
</details>

<details>
<summary><b>Vou ganhar quantos FPS?</b></summary>

Depende do PC e do jogo. O ganho maior costuma ser em **estabilidade**: menos travadinhas, tempo de resposta mais constante e menos programas disputando o PC com o jogo. Quem nunca otimizou o Windows, tem muitos programas abrindo com ele ou está com a memória fora do XMP costuma sentir mais diferença.
</details>

<details>
<summary><b>Preciso deixar o programa aberto?</b></summary>

Os ajustes da aba **Otimizar** ficam salvos no Windows, mesmo com o programa fechado. Já a **limpeza automática da memória**, o **atalho** e o **timer de 0,5 ms** só funcionam com o programa aberto. Por isso ele já vem configurado para **iniciar com o Windows**, minimizado perto do relógio, e fechar no X só esconde a janela. Se não quiser, desligue "Iniciar com o Windows" na aba Memória.
</details>

<details>
<summary><b>Uma atualização do Windows desfez meus ajustes. E agora?</b></summary>

O programa percebe e avisa. Abra a aba Otimizar: os itens desfeitos aparecem desligados, como "recomendado", e o programa oferece aplicar de novo.
</details>

<details>
<summary><b>Por que alguns itens aparecem acinzentados?</b></summary>

Eles não se aplicam ao seu PC no momento. Por exemplo, "Jogos em Alto desempenho" fica cinza até você escolher os jogos, e a telemetria da AMD aparece como "não instalada" se o driver não tiver essa coleta.
</details>

<details>
<summary><b>Funciona em notebook?</b></summary>

Sim. Em notebook, o "Desempenho máximo" e o "Desligar a hibernação" vêm desligados, porque gastam mais bateria ou tiram uma função útil. Você pode ligar se quiser.
</details>

---

## 🗑️ Como remover

1. Clique em **Reverter tudo**, se quiser desfazer os ajustes.
2. Na aba **Memória**, desligue **Iniciar com o Windows**.
3. Clique com o botão direito no ícone perto do relógio e clique em **Sair**.
4. Apague a pasta do programa.

---

## 🔒 Privacidade

- O programa **não coleta, não envia e não vende** nenhum dado.
- A **única** conexão com a internet serve para procurar atualizações neste repositório do GitHub.
- Tudo o que ele faz fica salvo **no seu PC**, em `log.txt`, para você conferir.

---

<div align="center">

Feito por **StiveN** para ajudar a comunidade.

Encontrou um problema ou tem uma sugestão? Abra uma [Issue](https://github.com/Stiven0101/StiveN-Optimizer/issues).

</div>
