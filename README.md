# DUBLASKIZON

## Versão mais recente — V88.98 para Windows

- [Baixar DUBLASKIZON-V88.98.zip](https://github.com/bruunomg/DUBLASKIZON/releases/download/V88.98/DUBLASKIZON-V88.98.zip)
- [Ver a release V88.98](https://github.com/bruunomg/DUBLASKIZON/releases/tag/V88.98)

Extraia o ZIP e abra `Dublaskizon V88.98.exe` ou `Dublaskizon_Portatil V88.98.exe`. O ZIP também contém o código-fonte desta versão.

- **Texto para Fala** permite desinstalar motores e pesos por componente, inclusive em pastas cadastradas em outros discos.
- **Requisitos** permite escolher onde instalar ferramentas e guardar modelos. O download dos novos pesos pode retomar do trecho já salvo.
- **Motores de voz** incluem VoxCPM2, Fish S2-Pro, F5-TTS PT-BR e IndexTTS 2. O IndexTTS 2 oficial sintetiza em inglês e chinês.

## Manual e histórico da V88.25

Atualização completa para Windows, com código-fonte e dois executáveis prontos.

- [Baixar o pacote completo e os executáveis](https://github.com/bruunomg/DUBLASKIZON/releases/tag/V88.25)
- [Tutorial em vídeo — playlist](https://www.youtube.com/playlist?list=PLK1xVaaFN88s)

## Começar

1. Baixe `DUBLASKIZON-V88.25.zip` no release e extraia a pasta `DUBLASKIZON V88.25`.
2. Abra `Dublaskizon V88.25.exe` ou `Dublaskizon_Portatil V88.25.exe`. Os dois executáveis contêm a mesma versão do aplicativo.
3. Em **REQUISITOS**, prepare os motores e ferramentas que pretende usar. Os modelos e ferramentas externos não estão incorporados ao EXE.
4. Selecione seu projeto e acompanhe o tutorial da playlist.

FFmpeg, FFprobe, FFplay e SoX são preparados em `%LOCALAPPDATA%/Dublaskizon/runtime/ferramentas_audio`, para reutilização entre projetos. As abas também reconhecem cópias locais. Ao preparar as ferramentas, cópias existentes podem ser reaproveitadas sem serem movidas.

## Recursos

- Clonagem e dublagem em lote, referências de voz, alinhamento, conferência de fala e logs de progresso.
- Revisão de cenas, aprovação/rejeição, redublagem, versões anteriores e lixeira do projeto.
- **Ouvir cena — Editor Simples e Editor Avançado**, com texto editável, navegação, recortes e geração de partes do TXT ou do áudio original.
- Integração com Audacity/OpenVINO para separação instrumental/vocal e supressão de ruído, preservando o original.
- Edição e mistura de som de fundo do original no dublado.
- Transcrição, tradução e revisão semântica, com mecanismos locais e provedores por API configuráveis.
- Tema, contexto, glossário, pesquisa de terminologia e indicação de origem dos termos.
- Texto para fala, ferramentas de conversão de áudio/vídeo e organização de projetos.
- Motor na memória com controle sincronizado e desinstalação seletiva dos componentes instalados.

## Últimas melhorias

- Escolha entre original, `ORIGINAL- sample-instrumental`, `ORIGINAL- sample-vocals` e `ORIGINAL- sample-vocals Suppression` ao dublar parte do áudio original, nos dois editores.
- O recorte abre à frente do Ouvir cena e recebe o foco. A edição usa uma cópia privada da faixa escolhida.
- Ferramentas de áudio compartilhadas entre projetos e tema atualizado da desinstalação por componentes.

Consulte também as notas `RELEASE_NOTES_V88.*.md` do pacote.

## Executar pelo código-fonte

Use Python com Tkinter e prepare as dependências do aplicativo. Para gerar os executáveis, consulte `Dublaskizon.spec`, `Dublaskizon_Portatil.spec` e `verify_frozen_build.py`. A versão fica em `app_version.py`.

Os projetos, áudios, modelos e chaves pessoais não fazem parte desta publicação. As APIs exigem configuração da chave e acesso ao modelo no respectivo provedor; assinatura de aplicativos não configura uma chave de API.

## Validação

Os dois executáveis foram auditados: 64 módulos exigidos presentes e bibliotecas externas pesadas ausentes. O ZIP foi conferido quanto à integridade e à pasta principal única. Os testes recentes verificaram seleção das quatro faixas, preservação dos áudios, troca de editores, foco da janela de recorte e reutilização das ferramentas entre projetos. A qualidade final de voz e tradução deve ser conferida no contexto do projeto.

Esta atualização é publicada na branch e no release **V88.25**; as versões anteriores e a branch `main` são preservadas.

## Guia dos recursos atuais

### Clonagem, dublagem e revisão

A aba **CLONAGEM + DUBLAGEM** encontra pares de áudio e TXT pela hierarquia relativa, organiza a fila e mostra os processos e mensagens. As configurações permitem escolher o motor/modelo, referência, idioma, alinhamento, conferência de fala e tratamento final. Quando habilitada, a preparação dos textos verifica áudios sem TXT e transcreve/traduz antes de iniciar a dublagem; o tema é opcional.

Na aba **REVISÃO**, acompanhe os totais por status, filtre a lista, ouça cenas e aprove, rejeite ou reduble. A engrenagem da redublagem dos rejeitados permite escolher opções do processamento em lote. Os controles de corte de silêncio e volume seguro também podem ser aplicados em lote. Registros de processos, histórico da cena e versões ajudam a conferir o que foi feito.

### Ouvir cena: Simples e Avançado

As duas opções ficam acima de **PARTES DO TXT E DOS ÁUDIOS ORIGINAIS DUBLADOS**. O **Simples** mantém o editor básico, o texto editável, opções de redublagem e os botões de gerar partes. O **Avançado** reúne as ferramentas adicionais de ondas, navegação e faixas tratadas. A troca verifica alterações pendentes.

No Avançado, use zoom horizontal, régua de tempo, indicadores de reprodução e navegação entre cenas. A lista lateral pode ser expandida, recolhida e organizada por áudio ou árvore. O menu do botão direito dá acesso às ações dos arquivos. As ondas tratadas podem ser mostradas ou ocultadas.

- **DUBLAR PARTE DO TXT:** gere uma parte a partir do texto editado e da referência escolhida.
- **DUBLAR PARTE DO ÁUDIO ORIGINAL:** escolha original, instrumental, vocals ou vocals Suppression e abra uma cópia para recortar. Faixas ainda não processadas ficam desativadas. A janela de recorte abre na frente do Ouvir cena.
- As partes geradas aparecem na lateral e podem receber um título pelo ícone de lápis.
- **RECUPERAR DUBLADO ANTERIOR** e **VOLTAR AO DUBLADO MAIS ATUAL:** alterne as versões mantendo o local do dublado.
- **DURAÇÃO EXATA DO ORIGINAL:** ajuste a duração pelo processamento existente ou acrescente silêncio ao final quando o dublado for menor.
- **LIXEIRA DO PROJETO:** mova os arquivos relacionados à cena mantendo a hierarquia; a confirmação é configurável.

### Audacity, OpenVINO e som de fundo

Em **REQUISITOS**, prepare Audacity e os componentes OpenVINO para usar a integração. **AUDACITY Music Separation** gera `ORIGINAL- sample-instrumental` e `ORIGINAL- sample-vocals`. **AUDACITY Noise Suppression** gera `ORIGINAL- sample-vocals Suppression`. O original é preservado; os resultados ficam associados à cena.

As faixas podem ser reproduzidas e usadas na escolha de referências, em recortes, na abertura no Audacity e no som de fundo. As operações mostram seu progresso na janela.

**COLOCAR COMO SOM DE FUNDO EM CIMA DO DUBLADO** permite escolher fontes, regular o volume e editar o fundo antes de misturá-lo. A edição completa mostra original, fundo editável e dublado, com reprodução separada ou combinada, seleção e ajustes de volume por trecho. Confira a prévia antes de aplicar e salvar.

### Transcrever e traduzir

Adicione arquivos ou pastas, arraste mídia para a lista ou carregue **WAV ORIGINAIS**. Escolha mecanismo, modelo, idioma e processamento para a transcrição; escolha o tradutor e o idioma de saída. Os mecanismos locais devem ser preparados antes do uso. O perfil Whisper-WebUI/large-v3 é oferecido pelo fluxo de dependências do Dublaskizon, sem depender de manter o Pinokio aberto.

É possível transcrever, traduzir, fazer as duas etapas e revisar a tradução. Os textos ficam editáveis, com salvamento no TXT correspondente. A visualização pode separar transcrição, tradução e revisão em painéis redimensionáveis. O duplo clique abre áudio/vídeo conforme o modo de reprodução escolhido. A navegação no player acompanha a seleção da lista.

Os resultados finais são organizados em **TRANSCRIÇÕES E TRADUÇÕES/TRANSCRIÇÕES** e **TRANSCRIÇÕES E TRADUÇÕES/TRADUÇÕES**, preservando as subpastas de entrada. Barras separadas mostram o andamento e a contagem; o log da seleção ajuda a entender itens marcados para revisar. Há controles de pausa e retomada, incluindo retomada de lotes salvos.

### APIs, revisão semântica e tema

As janelas de APIs permitem cadastrar/ativar chaves, informar URL e modelo, consultar modelos compatíveis e acessar o link de aquisição da chave. Há suporte configurável aos provedores oferecidos na interface, incluindo OpenAI/ChatGPT/Codex, Claude, Gemini e os perfis Luna/Sol. Acesso e cobrança dependem do provedor e da conta.

A revisão semântica compara o sentido e a naturalidade da tradução, registra os motivos quando recomenda **REVISAR** e preserva o resultado quando ocorre uma falha de API. Um resultado sem alertas continua precisando de conferência no contexto da cena.

Em **TEMA / JOGO / GLOSSÁRIO**, informe a obra e seu contexto, escolha IA local ou por API e pesquise a terminologia. O processamento pode usar os transcritos para alimentar contexto, glossário e vocabulário. Os termos têm indicação de origem e podem ser acrescentados manualmente no formato `texto => referência`. As equivalências aparecem em verde e podem ser filtradas. O tema pode ser salvo, importado, exportado ou resetado; **SEM TEMA** desativa sua aplicação.

### Requisitos, ferramentas compartilhadas e motor na memória

Os motores e bibliotecas são preparados separadamente do EXE. FFmpeg, FFprobe, FFplay e SoX ficam em `%LOCALAPPDATA%/Dublaskizon/runtime/ferramentas_audio`; as abas procuram esse local quando não encontram cópias locais. **Preparar ferramentas** também reaproveita arquivos já disponíveis, sem mover a origem.

**MOTOR NA MEMÓRIA** permite manter o motor preparado para usos seguintes, conforme as regulagens e o estado mostrado. O controle no Ouvir cena é sincronizado com o da tela principal. O consumo real depende do modelo, do dispositivo e dos outros processos ativos.

**DESINSTALAR TUDO / POR PARTES** apresenta componentes com caixas de seleção e tamanhos estimados. É possível escolher motores, ferramentas, caches e modelos locais. Itens compartilhados são identificados; instalações externas compatíveis usam seus desinstaladores oficiais. Revise a lista e confirme antes de remover. Projetos e configurações pessoais são preservados pelo fluxo gerenciado.

### Outras ferramentas

**TEXTO PARA FALA** gera áudio a partir de texto e referências disponíveis. **PERSONALIZADA** organiza referências por personagem/modelo e saídas próprias. Os conversores ajustam duração e formato de áudio, processam vídeo e permitem substituir áudio de vídeo. As ferramentas WEM e de comparação por frequência auxiliam a organizar arquivos e pares de projetos maiores. O guia e o histórico abaixo mantêm as explicações detalhadas desses fluxos.


## Manual detalhado de uso e desenvolvimento

## Funcionalidades

A aplicação reúne clonagem e dublagem, revisão, dublagem personalizada, texto para fala, transcrição e tradução, conversores de áudio e vídeo, troca de áudio de vídeo, organização WEM, preparação de referências, separação por frequência e comandos. As seções abaixo explicam os fluxos de uso.

A área de dublagem organiza filas, modelos, modos de geração, perfis de voz, referência de áudio, pronúncia do R, progresso, cancelamento e logs. A Revisão permite ouvir cenas, editar textos, aprovar, rejeitar, redublar, escolher outro áudio original, consultar histórico e abrir pares no Audacity.

A janela **OUVIR CENA** possui player FFplay, navegação, formas de onda original/dublado, duração e metadados, comparação proporcional entre faixas, marca vertical de final e busca por clique: clicar na onda inicia o áudio no ponto correspondente quando o FFplay interno está selecionado. A janela também preserva o editor compacto de texto português, menus contextuais, ações de revisão e barras de clonagem/dublagem.

Os conversores trabalham com formatos de áudio comuns e mantêm a hierarquia relativa. O filtro WEM aceita arquivos de qualquer extensão, extrai IDs, gera prévias, trata mapas Wwise, ajusta números, renomeia com segurança e permite desfazer a última operação. A ferramenta de clonagem seleciona, une, corta, normaliza e exporta áudios para OmniVoice VoiceStudio, ElevenLabs Instant e ElevenLabs Professional.

## Requisitos

Para executar a versão-fonte, use Windows com Python 3.12 ou mais recente, que é a versão recomendada pelos scripts de compilação e pelo fluxo OmniVoice. O aplicativo utiliza Tkinter, que precisa estar disponível na instalação do Python. O suporte a arrastar-e-soltar usa `tkinterdnd2` quando instalado. A janela REQUISITOS prepara os componentes externos selecionados.

FFmpeg, FFprobe e FFplay são necessários para conversão, leitura de metadados e reprodução interna. SoX pode ser usado pela conversão de duração. O OmniVoice e o modelo escolhido são dependências do fluxo de síntese, enquanto o Audacity é opcional para revisão em duas faixas.

| Dependência | Obrigatoriedade | Uso |
|---|---|---|
| Python + Tkinter | Obrigatória para executar a fonte | Interface desktop |
| `tkinterdnd2` | Opcional | Arrastar-e-soltar |
| `pydub` | Recomendada | Processamento auxiliar de áudio |
| `ffmpeg-python` | Recomendada | Integração Python com FFmpeg |
| `numpy` e `scipy` | Recomendadas para preparação de clonagem | Análise e processamento |
| FFmpeg/FFprobe/FFplay | Necessários para recursos de áudio | Conversão, metadados e reprodução |
| SoX | Opcional | Ajuste de duração com melhor precisão em alguns fluxos |
| OmniVoice | Necessária para síntese OmniVoice | Geração de voz |
| Audacity | Opcional | Revisão e comparação de faixas |

## Instalação para desenvolvimento

Clone o repositório e crie um ambiente virtual. No Windows PowerShell:

```powershell
git clone https://github.com/bruunomg/DUBLASKIZON.git
cd Dublaskizon
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Se a instalação do `tkinterdnd2` não for desejada, o aplicativo continua podendo funcionar sem arrastar-e-soltar, desde que as outras dependências necessárias ao fluxo escolhido estejam disponíveis.

Os binários FFmpeg/FFprobe/FFplay e SoX não são distribuídos por este repositório. Instale-os no `PATH` ou use o botão **BAIXAR / PREPARAR FERRAMENTAS** dentro do aplicativo, quando permitido pelo ambiente. Os motores de voz podem ser preparados nos ambientes isolados gerenciados pela janela REQUISITOS.

## Executar a aplicação

A partir da raiz do projeto:

```powershell
python Dublaskizon.py
```

O programa pode ser iniciado depois de selecionar uma pasta de projeto pela interface. O aplicativo não deve receber, no repositório, áudios ou textos reais do usuário.

## Estrutura esperada de um projeto de dublagem

O Dublaskizon usa uma chave relativa formada pela subpasta e pelo nome-base, sem extensão. Por exemplo, `CAP01/cena.wav` corresponde a `CAP01/cena.txt` e resulta em `CAP01/cena.wav` na pasta `dublado`. Isso permite repetir nomes-base em capítulos diferentes sem colisão.

```text
PROJETO_DUBLAGEM/
├── Dublaskizon.exe                 # gerado localmente; não versionar
├── WAV ORIGINAIS/
├── TXT TEXTO PORTUGUES/
├── TXT TEXTO ORIGINAL/
├── TXT TEXTO do WAV TRANSCRITO e TRADUZIDO/
├── OUTRAS TRADUÇÕES/
├── dublado/
├── revisoes/
├── TRANSCRIÇÕES E TRADUÇÕES/
│   ├── TRANSCRIÇÕES/
│   └── TRADUÇÕES/
├── lixeira do projeto/
└── REDIMENSIONAR ÁUDIO PARA CLONAR/
```

A criação da estrutura é explícita pela interface. Configurações locais, caches de modelos, arquivos de projeto e saídas estão no `.gitignore` para reduzir o risco de publicação acidental.

## Compilar o executável no Windows

A compilação precisa ser feita no Windows, pois o PyInstaller gera o executável para o ambiente em que é executado. Com Python ativo, execute:

```powershell
.\build_exe.bat
```

O resultado será criado em `dist`, com o número da versão definido em `app_version.py`. Para um executável portátil que incorpora Python e bibliotecas, use:

```powershell
.\build_exe_portatil_sem_python.bat
```

FFmpeg, FFprobe, FFplay, SoX, OmniVoice, modelos e Audacity continuam sendo dependências externas. Consulte `LEIA-ME_BUILD_DUBLASKIZON.md` para o procedimento detalhado e as limitações de distribuição.

## Preparação de áudio para clonagem via CLI

A ferramenta de preparação também pode ser executada pela linha de comando:

```powershell
python main.py --input arquivo.mp3 --target omnivoice
python main.py --input voz_01.wav voz_02.flac --target eleven_instant --format mp3 --bitrate 256k
python main.py --input pasta\gravacao.wav --target eleven_pro --block-minutes 30 --json
```

As saídas são organizadas em `REDIMENSIONAR ÁUDIO PARA CLONAR\omnivoice`, `elevenlabs_instant` e `elevenlabs_pro`. Os limites de duração e tamanho são parâmetros conservadores de preparação e não substituem a validação da plataforma de destino.

## Testes

Os testes são scripts independentes. Em um ambiente Linux de CI com display virtual, execute:

```bash
python3 -m py_compile *.py
for test_file in test_*.py; do
  xvfb-run -a python3 "$test_file" || exit 1
done
```

No Windows, execute os testes individualmente com Python e forneça um ambiente Tkinter funcional. A suíte cobre descoberta recursiva, hierarquia, temas, atalhos, conversores, WEM, preparação de clonagem, player, ondas, seek por clique, atualização pós-redublagem e organização da lista de Revisão.

## Privacidade e segurança antes do commit

Não publique arquivos `Dublaskizon_interface.json`, `voz_config.json`, `revisao_config.json`, `revisao_estado.json`, tokens, chaves de API, caches do Hugging Face, áudios, TXT, mapas reais, logs com caminhos pessoais ou pastas de saída. O `.gitignore` já exclui os principais padrões, mas a revisão manual continua obrigatória antes do primeiro `git push`.

Confira o conteúdo que será enviado:

```bash
git status --short
git diff --cached --stat
git diff --cached
```

Se houver um segredo publicado por engano, remova-o do histórico do Git e revogue-o no serviço correspondente; apagar somente o arquivo no commit mais recente não é suficiente.

## Documentação

| Arquivo | Conteúdo |
|---|---|
| `PRD_DUBLASKIZON.md` | Requisitos do produto, fluxos, arquitetura, critérios e roadmap |
| `LEIA-ME_BUILD_DUBLASKIZON.md` | Uso detalhado, estrutura do projeto e build |
| `voice_clone_requirements_notes.md` | Notas da ferramenta de preparação para clonagem |
| `Dublaskizon_TUTORIAL.pdf` | Manual visual incorporado ao build |
| `CONTRIBUTING.md` | Fluxo recomendado para contribuições e pull requests |

## Licença

Nenhuma licença de código aberto foi definida neste pacote. Antes de tornar o repositório público ou aceitar contribuições externas, escolha uma licença adequada e adicione o arquivo `LICENSE`. Sem uma licença explícita, os direitos autorais permanecem com o titular do código.

## Edição direta na janela OUVIR CENA

A janela **OUVIR CENA** possui o modo **EDITAR** para ajustes rápidos sem abrir o Audacity. Clique em **EDITAR** e arraste sobre uma forma de onda para selecionar um trecho. Em **ORIGINAL**, a faixa é somente leitura: use **COPIAR** ou **Ctrl+C** para colocar o trecho no buffer de áudio. Na forma **DUBLADO**, clique em um ponto para indicar a inserção ou arraste para selecionar uma área de substituição; use **COLAR** ou **Ctrl+V** para inserir o trecho copiado. **CORTAR** remove somente a seleção da faixa DUBLADO, como medida de segurança para preservar o original.

O comando **SALVAR** escreve o WAV dublado editado por meio de arquivo temporário e substituição atômica. Antes da troca, uma cópia é arquivada em `revisoes/<subpasta>/<cena>_edit_vNN.wav`. O player para ao entrar no modo EDITAR, as formas de onda e os metadados são recalculados em memória, e alterações pendentes são protegidas ao navegar para outra cena ou sair do modo. A edição direta exige WAV PCM legível com características compatíveis para copiar e colar; arquivos em outros formatos continuam disponíveis para reprodução e conversão pelos fluxos próprios.

Os atalhos **Ctrl+C** e **Ctrl+V** no Canvas das ondas atuam sobre o buffer de áudio. No editor de texto português, os mesmos atalhos continuam sendo os atalhos padrão de texto, sem conflito com a edição da faixa.


### RECORTAR, DELETE e atalhos

No modo **EDITAR**, **RECORTAR** e **Ctrl+X** fazem duas ações: copiam o trecho selecionado para o buffer e removem esse trecho da faixa **DUBLADO**. Isso permite colar o conteúdo posteriormente com **COLAR** ou **Ctrl+V**. Já **DELETE** e a tecla **Delete** somente removem o trecho selecionado do **DUBLADO**; o áudio removido não substitui o conteúdo do buffer de colagem. Em ambos os casos, a alteração fica apenas em memória até o usuário clicar em **SALVAR**.

A faixa **ORIGINAL** continua protegida: não pode ser cortada nem apagada. Ela serve como fonte para **COPIAR**, permitindo transferir partes para o DUBLADO. O botão **SALVAR** cria backup do dublado anterior em `revisoes` antes de confirmar a substituição.


### Reprodução e salvamento durante a edição

Enquanto o modo **EDITAR** estiver ativo, pressione **Espaço** com a janela OUVIR CENA em foco para alternar entre reproduzir e pausar a faixa editada. O áudio dublado é materializado em uma cópia WAV temporária validada antes de ser enviado ao FFplay; por isso, depois de colar um trecho do ORIGINAL no DUBLADO, a reprodução já usa a edição atual em memória, mesmo antes de SALVAR. Ao pausar, o próximo Espaço retoma a partir do tempo pausado.

O botão **SALVAR** interrompe a reprodução antes de gravar, escreve um novo cabeçalho e todos os frames em arquivo temporário, confere canais, largura de amostra, frequência e quantidade de frames, e somente então substitui o WAV dublado carregado. O arquivo anterior é arquivado em `revisoes` antes da substituição.

Além da tecla **Delete**, a tecla **Backspace** e o botão **DELETE** removem a seleção do DUBLADO sem alterar o buffer copiado. **RECORTAR** e **Ctrl+X** continuam copiando e removendo a seleção para que ela possa ser colada posteriormente.

Os botões **DESFAZER** e **REFAZER** ficam à esquerda de **SALVAR**. No modo EDITAR, **Ctrl+Z** desfaz a última alteração de frames e **Ctrl+Y** refaz uma alteração desfeita. O histórico vale para a cena atual, é limpo quando uma nova alteração é feita e é reiniciado após um salvamento bem-sucedido.

A reprodução agora interrompe qualquer preview antigo antes de recriar a cópia temporária. Depois de copiar um trecho do ORIGINAL e colá-lo no DUBLADO, o início por botão ou por Espaço reproduz os frames atuais em memória, com validação do cabeçalho e da quantidade de frames, em vez de tocar a versão antiga do arquivo no disco.

A janela OUVIR CENA usa o controle nativo de maximizar/restaurar da barra de título do Windows, junto dos controles nativos de minimizar e **X FECHAR**. Ao maximizar, o painel de texto absorve o espaço vertical disponível e os controles inferiores permanecem acima da barra de tarefas. Ao restaurar, a geometria normal da janela volta pelo próprio Windows.

## Dublagem personalizada por áudio-modelo

A versão modificada inclui a aba **PERSONALIZADA**. Ela permite cadastrar vários áudios-modelo de voz, selecionar um deles e gerar apenas as cenas escolhidas em `dublados personalizados/`.

O OmniVoice atual recebe uma única referência de áudio por síntese. Por isso, não existe transferência nativa e independente de **timbre de um áudio** + **entonação/prosódia exata de outro**. A aba usa o áudio-modelo como referência de identidade/timbre e, depois da síntese, aproxima a duração, as pausas e o envelope de intensidade do áudio original. A entonação/pitch exata do original não é prometida.

Na aba **REVISÃO**, o seletor de fonte permite alternar entre **Dublados** e **Dublados personalizados**. A janela **OUVIR CENA** acompanha essa escolha; os personalizados podem ser ouvidos, editados e redublados. Para uma redublagem personalizada, o programa reutiliza automaticamente o áudio-modelo registrado no manifesto da cena.



## Histórico detalhado das versões anteriores

As notas abaixo descrevem cada atualização na época em que foi feita. Para o comportamento atual, consulte o guia acima e as notas V88 do pacote.

<details>
<summary>Expandir o histórico completo de recursos e correções</summary>

## Organização v17
Os testes foram preservados no pacote separado DUBLASKIZON-86-testes-desenvolvimento-v52.zip. Não são necessários para executar nem compilar a ferramenta. Para executá-los, extraia esse pacote sobre a mesma pasta-pai deste projeto: os arquivos test_*.py devem ficar ao lado de Dublaskizon.py, como antes. Para revisão por outra IA, envie o pacote principal e, quando precisar dos testes, esse pacote complementar. Todos os módulos de execução, recursos e scripts de compilação mantêm seus caminhos. A separação não altera dependências de execução; compilação completa não foi executada nesta atualização.


## Dividir e mover trechos — v18
1. Abra OUVIR CENA e clique em EDITAR.
2. Clique no ponto da onda DUBLADO onde deseja dividir. Use Ctrl+I ou DIVIDIR (Ctrl+I). Repita para criar mais partes.
3. Arraste a barra verde do trecho, acima da onda. O número identifica o trecho, mesmo quando sua ordem muda. Ao cruzar outro trecho, o editor reorganiza as partes sem sobreposição e sem apagar amostras.
4. Os espaços deixados livres viram silêncio. Ao mover para além do fim, a duração pode aumentar. O áudio ORIGINAL não é alterado.
5. Ouça a prévia. DESFAZER/REFAZER também restauram as divisões e posições. SALVAR grava o WAV montado e mantém o backup do áudio anterior.
6. As divisões são registradas em revisoes/.dublaskizon_trechos.json (um arquivo por projeto, sem cópias do áudio). Leve também esse arquivo ao mover o projeto para outro computador. O WAV funciona sozinho; sem esse registro, o editor o reabre como um único trecho. Se o áudio for alterado externamente, o registro antigo é ignorado para preservar o conteúdo atual.

Recortar, excluir e colar preservam as divisões restantes. DESFAZER restaura o áudio e as divisões anteriores. Os controles de duração continuam em 1% por clique.

Validação: testes de divisão exata por amostras, mono/estéreo, PCM 8–32 bits, silêncio, troca de ordem com trechos de durações diferentes, eventos de arraste, histórico, recortar/colar, salvamento WAV e reabertura do registro de divisões. Sintaxe dos módulos e integridade dos ZIPs verificadas. A aparência não pôde ser validada neste ambiente porque o Tk instalado não inicializa; não foi gerado um novo EXE. Os dois scripts de compilação incluem o novo módulo audio_clip_timeline.


## Correção v19 — colar preservando divisões
COLAR mantém os trechos existentes separados e cria um novo trecho para o áudio colado. Ao colar dentro de um trecho, suas partes antes e depois da inserção também ficam separadas. Uma seleção é substituída normalmente, preservando as divisões que ficam fora dela. O restante da linha do tempo se desloca conforme a duração inserida, como antes. Funciona com cópias do ORIGINAL e do DUBLADO, histórico de desfazer/refazer e registro das divisões.


## Correção v20 — duração e silêncio preservam divisões
Os botões −/+ continuam ajustando o áudio inteiro em 1%, mas agora reposicionam as divisões sem unir os trechos. Cortar silêncio mantém as divisões restantes e remove apenas as extremidades detectadas; partes inteiramente contidas no silêncio removido desaparecem. Os espaços internos permanecem em silêncio. A preservação também funciona no histórico e no registro salvo das divisões. Testado com FFmpeg real, ajustes para mais/menos, corte das extremidades, histórico e reabertura dos metadados.


## Correção v21 — seleção visível e Delete
Clique na barrinha de um trecho para selecioná-lo: ela e a região correspondente da onda ficam em tom escuro. O destaque indica seleção para qualquer ação, não somente exclusão. Clique e arraste a barrinha para mover (pequenos movimentos involuntários do mouse são ignorados). Delete ou Backspace excluem o trecho selecionado; copiar/recortar/colar e seus atalhos funcionam na barrinha. Arraste sobre a onda para selecionar somente uma região. Delete e Recortar preservam os trechos fora da região removida e não unem as divisões. A exclusão continua removendo a duração selecionada e deslocando o áudio seguinte, como antes. Testados clique/arraste, seleção, exclusão total de um trecho e parcial, recorte, área de transferência e histórico; a aparência não foi validada visualmente neste ambiente.


## v22 — reproduzir a partir da seleção
No modo EDITAR, clique na onda ou selecione um trecho: Espaço inicia no ponto clicado ou no início da seleção. INICIAR DUBLADO usa esse mesmo ponto na prévia editada. Espaço novamente pausa; outro Espaço continua da pausa. Um novo clique redefine o início. Sem seleção, a reprodução começa do início. O posicionamento usa o player FFplay interno; o player externo do Windows mantém suas limitações de busca. Testados seleção de ponto/intervalo, seleção invertida, pausa/retomada, novo clique e reprodução fora do modo EDITAR.


## v23 — Dublar parte do TXT e montar a cena
1. Abra OUVIR CENA na Revisão ou na Dublagem Personalizada e clique DUBLAR PARTE DO TXT.
2. A janela abre uma cópia do texto atual. Exclua o que não deseja e deixe somente a frase da parte. Isso não altera o TXT principal.
3. DUBLAR usa a referência original da cena. Em Dublados personalizados/Dublagem Personalizada, usa o modelo registrado para a cena (ou o modelo ativo da aba personalizada). DUBLAR COM OUTRO ÁUDIO permite escolher outra referência. Se o modelo personalizado estiver ausente, escolha uma referência; não é usada silenciosamente uma voz normal.
4. A geração cria PARTE (1), PARTE (2), etc., na coluna direita, com rolagem. A numeração é independente para cada cena e para dublagem normal/personalizada. Cada resultado permanece salvo ao reabrir a ferramenta.
5. Clique numa PARTE para abrir seu áudio e TXT em outra janela. Ela já abre no modo EDITAR. Use COPIAR PARTE INTEIRA ou selecione um trecho e use COPIAR/Ctrl+C.
6. Na janela principal, ative EDITAR, clique no ponto desejado do DUBLADO e use COLAR/Ctrl+V. As divisões existentes continuam separadas; use Desfazer/Refazer e SALVAR normalmente.
7. Repita DUBLAR PARTE DO TXT para gerar outras frases. Editar/salvar o texto de uma parte só altera o TXT daquela parte.

Os resultados ficam em revisoes/partes_txt/<identificador da cena>/parte_0001, parte_0002, etc. Cada pasta contém parte.wav, texto.txt e info.json. Leve a pasta revisoes junto ao mover o projeto. As partes não substituem áudios/TXTs principais nem partes anteriores. O botão CANCELAR/FECHAR interrompe a geração daquela parte. O áudio é compatibilizado com os canais, taxa de amostragem e profundidade PCM do dublado principal para permitir colagem. As partes personalizadas usam o modelo de voz, sem esticar uma frase parcial à duração da cena original inteira.

Validação: inferência simulada verificando os parâmetros OmniVoice; testes reais de conversão PCM/float com FFmpeg, arquivos separados e imutabilidade da cena principal, numeração persistente, fontes normal/personalizada independentes, referência correta, cópia entre janelas preservando divisões, Desfazer, falha e cancelamento de subprocesso. Testes anteriores de Revisão e Dublagem Personalizada também passaram. Geração real do modelo OmniVoice, aparência da interface e compilação EXE não foram validadas neste ambiente. Os scripts de compilação incluem scene_parts.


## v24 — botões da janela Dublar parte do TXT
O editor usa layout com rodapé reservado: somente o campo de texto expande. SALVAR ALTERAÇÃO grava rascunho.txt na pasta de partes da cena, sem modificar o TXT principal; ao reabrir, o rascunho é recuperado. REDUBLAR gera uma nova parte com a referência atual; REDUBLAR COM OUTRO ÁUDIO permite escolher a referência. CARREGAR TXT PRINCIPAL repõe o texto completo na janela para preparar outra parte (clique SALVAR ALTERAÇÃO para substituir o rascunho). CANCELAR / FECHAR continua disponível durante a geração. A janela possui barra de rolagem no texto. Testes de callbacks com widgets simulados passaram; aparência em Tk real e inferência OmniVoice não foram validadas neste ambiente.


## v25 — zoom horizontal das ondas
Ctrl + roda do mouse sobre ORIGINAL, DUBLADO ou a barra de trechos amplia/reduz as duas ondas juntas. O ponto sob o mouse permanece como referência ao ampliar. O controle superior tem uma linha e uma bolinha: centro = 100%, direita amplia, esquerda reduz; faixa de 12,5% a 800%. O botão 100% restaura o tamanho normal. A barra horizontal abaixo das ondas navega pelas duas faixas e pelos trechos sincronizados. O zoom apenas altera a visualização, sem mudar duração, tom ou arquivos. Funciona também nas janelas das partes. Clique, seleção, divisão e arraste consideram o zoom e a posição da rolagem. Os picos da onda guardam mais detalhes; somente o trecho visível é desenhado. Testados sincronismo, posição sob o mouse, seleção/divisão/arraste após rolagem, limites, controle circular e preservação do PCM; aparência em janela real não validada neste ambiente.


## v26 — menu da Dublagem Personalizada e busca
Botão direito na lista personalizada: ouvir cena, abrir local do áudio original/personalizado, copiar nome e pastas. Ctrl+F abre busca não modal: pesquisa enquanto digita, conta resultados e navega por Anterior/Próximo, Enter/F3 e Shift+Enter/F3. Com foco em um botão, usa a lista visível da janela. Nas listas ignora maiúsculas e acentos; palavras podem aparecer em qualquer ordem. Busca em blocos com cancelamento da consulta anterior para manter a interface responsiva. Inclui o zoom da v25. Testes de lógica com controles simulados passaram; interface gráfica real não validada neste ambiente.


## v27 — seleção visível na busca em todas as abas
Ctrl+F destaca o resultado atual com fundo azul e texto branco mesmo com o foco na busca. Anterior/Próximo continuam selecionando e trazendo o arquivo para a área visível; as cores anteriores da linha são restauradas ao navegar. Abrange listas e tabelas de Revisão, Clonagem + Dublagem, Dublagem Personalizada, conversões, filtro, redimensionamento, compactação e troca de áudio. O seletor superior permite escolher entre as listas visíveis da aba, inclusive áudios dublados, vídeos e originais extraídos. Controles de abas ocultas são ignorados. Seleção das conversões fica independente da seleção do texto da busca. Testes com controles simulados cobrem destaque, restauração, próxima/anterior, abas ocultas, troca de lista, seleção em tabelas sem foco, cancelamento e busca incremental. Interface gráfica real não validada neste ambiente.


## v28 — volume do áudio dublado
Em OUVIR CENA, ative EDITAR e use − VOLUME / VOLUME + ao lado de DIVIDIR. Cada clique solicita −1 ou +1 dB no áudio dublado inteiro da cena atual; a seleção não limita este ajuste. Ouça com INICIAR DUBLADO e use SALVAR para gravar; DESFAZER/REFAZER funcionam normalmente. O original e outros arquivos não são alterados. Processamento vetorizado em float64/NumPy, já incluído nas dependências, sem compressão dinâmica nem codificação com perdas. Mantém taxa, canais, profundidade PCM e número de amostras. O ganho positivo fica limitado a pico de amostra de −1 dBFS; se o áudio já ultrapassa esse teto, o botão + não aumenta nem reduz o volume. A mensagem informa quanto foi aplicado. O teto evita saturação das amostras, mas não é medição de true peak; ruídos existentes também são amplificados. Há arredondamento inerente ao retorno para PCM inteiro. Não é aplicado ruído de dither. Trechos, IDs, posições e silêncios preservados. Testes passaram em PCM 8/16/24/32 bits estéreo, saturação, silêncio, isolamento do original, desfazer/refazer e regressões de duração/zoom. Interface gráfica real não validada neste ambiente. Referência conceitual de ganho: https://www.ffmpeg.org/ffmpeg-filters.html#volume


## v29 — pedido para alterar personagem
Em OUVIR CENA, marque Pedido para alterar personagem da dublagem personalizada. Ao usar REDUBLAR (ou REDUBLAR ÁUDIO PERSONALIZADO), abre ÁUDIOS MODELO DE VOZ, com lista, + ADICIONAR MODELO, REMOVER MODELO, OUVIR MODELO, PARAR, CANCELAR e USAR MODELO E CONTINUAR. Reutiliza a biblioteca e a preparação de modelos da aba personalizada; remover tira o modelo da lista, sem apagar o arquivo. A prévia toca diretamente no diálogo. Cancelar não inicia geração. A confirmação continua pelo fluxo existente de pronúncia do R e confirmação da cena. A saída continua na fonte da cena atual: personalizada fica em dublados personalizados; dublado normal continua em dublado. Na saída personalizada, o manifesto registra a referência após o WAV ter sido substituído com sucesso. A opção começa desmarcada. REDUBLAR COM OUTRO ÁUDIO conserva seu seletor existente. Testes com UI e síntese simuladas validaram diálogo, callbacks, cancelamento, referência de geração, destino personalizado e manifesto; testes anteriores de integração personalizada e destino de redublagem também passaram. OmniVoice e aparência real da janela não validados neste ambiente.


## v30 — correção dos botões de duração
Os botões DURAÇÃO usam o mesmo convert_longer da pasta maior do conversor (SoX tempo quando disponível; FFmpeg atempo como alternativa). Cada trecho dividido é processado independentemente, mantendo IDs e espaços de silêncio escalados com a duração; não recorta mais as divisões sobre uma onda inteira esticada. Cliques consecutivos usam a mesma base, evitando acumular processamento: cada clique muda 1 ponto percentual da duração-base, + aumenta duração/diminui velocidade e − diminui duração/aumenta velocidade. + seguido de − retorna exatamente à base. Faixa deste ajuste: 50% a 200%; outro tipo de edição estabelece uma nova base. DESFAZER/REFAZER preservam a base e a porcentagem. Mantém formato PCM e duração-alvo em amostras; diferenças de tamanho do processador são ajustadas somente no fim de cada trecho. Testado com FFmpeg real em áudio sintético: tom, duração, correspondência ao conversor por trecho, cliques sem processamento cumulativo, retorno exato, volume, silêncio, seleção, divisões e histórico. O áudio específico com som robótico e a interface real não foram avaliados; o processamento de tempo não garante ausência de artefatos em qualquer sinal.


## v31 — saída somente com áudios finalizados
Síntese e processamento de expressão da Revisão e Dublagem Personalizada passam a usar revisoes/_intermediarios, com nomes exclusivos e subpastas preservadas. Somente o WAV concluído é transferido para a saída. Se o Windows impedir a remoção de um intermediário, ele permanece em revisoes, sem poluir dublados personalizados. O manifesto JSON permanece na saída, pois guarda a associação dos personagens. Testes de referência, destino e integração passaram com geração simulada.


## v32 — seleção múltipla de trechos
Em OUVIR CENA / EDITAR: Ctrl+A seleciona todas as divisões do dublado; Ctrl+clique marca/desmarca trechos individuais; Shift+clique seleciona do trecho âncora ao clicado, inclusive os intermediários, nos dois sentidos. Funciona nas barras e, com modificadores, sobre os trechos na onda. Os trechos selecionados ficam escuros. Clique simples na barra seleciona apenas um e permite o arraste habitual; a seleção múltipla não implementa movimentação em grupo. Ctrl+A dentro de um campo de texto mantém a seleção do texto. Copiar concatena apenas os trechos selecionados em ordem; Delete/Recortar removem apenas eles, preservando os desmarcados; Colar substitui os selecionados e insere o conteúdo no primeiro ponto, sem apagar os intermediários desmarcados. Desfazer restaura áudio e divisões. Testes de seleção, realce, operações não contíguas, exclusão total, histórico, zoom e início de reprodução passaram com controles simulados; interface real não validada neste ambiente.


## v33 — arraste da seleção em grupo
Depois de selecionar os trechos, solte Ctrl/Shift e arraste a barra de qualquer trecho selecionado. O clique preserva a seleção; todos acompanham o deslocamento do mouse, mantendo as distâncias entre si. O primeiro trecho limita o grupo no início da faixa. Colisões deslocam os trechos não selecionados para evitar sobreposição/perda de áudio. A seleção permanece após soltar e DESFAZER/REFAZER preservam posições e PCM. Testes passaram para todos/alguns selecionados, deslocamento em ambos os sentidos, limite zero, colisões, zoom, rolagem e histórico. Interface real não validada.


## v34 — projetos com milhares de áudios
Descoberta de WAV/TXT por enumeração de diretórios, sem resolver no disco cada caminho repetidamente; mantém subpastas, preferência WAV e exclusão de arquivos internos. Dublagem Personalizada atualiza o índice em segundo plano sem chamadas Tk no worker, impede scans simultâneos e mantém a seleção; lista idêntica não é redesenhada. Revisão não recria a lista sem mudanças e atualiza apenas as linhas de status alteradas. Clonagem + Dublagem insere a lista em lote. O controlador de revisão personalizado recebe o índice já carregado. OUVIR CENA normaliza a playlist sem resolver milhares de caminhos no disco, resolvendo o par atual sob demanda. Busca FFmpeg/SoX verifica executáveis diretamente na raiz e recorre somente nas pastas de ferramentas (ferramentas_audio/tools/sox), evitando percorrer a árvore de áudios em cada aba. Tradução automática não reconfigura textos e variáveis idênticos, evitando redesenhos e callbacks repetidos. Teste local com 5000 pares: índice em aproximadamente 0,34s; playlist com 9 resoluções de caminho, somente o par atual. Testes de índices, seleção, atualização em segundo plano, ferramentas portáteis, reprodução exata nos conversores, integração personalizada e traduções passaram. Medição sintética em disco local, não garante o mesmo tempo em outros discos; interface real não validada neste ambiente.


## v35 — outras traduções em Ouvir cena
Acima do texto, SELECIONAR OUTRA TRADUÇÃO abre um TXT para a cena atual e ativa Usar no redublar. O texto aparece editável; Salvar alteração grava a alternativa com backup sem sobrescrever o principal. Desmarcar Usar no redublar ou MOSTRAR TEXTO DA TRADUÇÃO PRINCIPAL retorna ao principal. Os botões REDUBLAR, REDUBLAR COM OUTRO ÁUDIO e REDUBLAR ÁUDIO PERSONALIZADO capturam o texto exibido. Edições não salvas pedem confirmação antes de trocar de tradução. A opção da aba Revisão também se chama Usar no redublar. Seleção de TXT avulso fica vinculada à cena durante a sessão. Testes de visualização/carregamento, salvamento isolado, encaminhamento do texto, principal, integração personalizada e destinos passaram com controles/síntese simulados; interface real e OmniVoice não validados.


## v36 — pastas de OUTRAS TRADUÇÕES em Ouvir cena
A seleção avulsa de TXT foi substituída pelos mesmos diretórios usados pela Revisão. MOSTRAR TEXTO DA TRADUÇÃO PRINCIPAL fica à esquerda; as pastas ficam à direita, organizadas em linhas de até três botões. Clicar na pasta usa o seletor da Revisão e carrega o TXT correspondente à cena/subpasta, ativando Usar no redublar quando encontrado. Se faltar o TXT, mantém o principal e informa o motivo. ESCOLHER PASTA OUTRAS TRADUÇÕES permite trocar a raiz, como na Revisão. Testes de descoberta real de pastas, correspondência, fallback e retorno ao principal passaram; interface gráfica real não validada.


## v37 — botões de traduções compactos
Removido o botão Escolher pasta outras traduções de Ouvir cena. Usar no redublar fica à direita na linha da tradução principal. Pastas usam fonte/padding da Revisão, largura natural sem esticar. Principal permanece à esquerda.


## v38 — carregar pastas/personagens na Dublagem Personalizada
ADICIONAR PASTA acumula pastas dentro de WAV ORIGINAIS, incluindo subpastas. ADICIONAR TODAS DO PERSONAGEM pede o nome exato da pasta e inclui todas as ocorrências em qualquer capítulo, sem diferenciar maiúsculas/minúsculas e sem confundir nomes parecidos ou nomes dos arquivos. As escolhas se somam sem duplicar cenas. Apenas pares áudio/TXT entram na lista. MOSTRAR TODAS AS CENAS limpa o filtro. Ao alterar o filtro as cenas visíveis ficam selecionadas; revise a seleção antes de DUBLAR PERSONALIZADOS. ATUALIZAR CENAS mantém o filtro durante a sessão e inclui novos pares correspondentes. O filtro usa o índice em memória; preserva caminhos relativos e não altera arquivos nem outras abas. Testes de subpastas, nomes repetidos, duplicatas, TXT, recarga e limpeza passaram, assim como integração personalizada e projeto de 5000 pares. Interface real não validada neste ambiente.


## v39 — árvore de pastas dos personagens
ADICIONAR TODAS DO PERSONAGEM abre uma árvore somente de pastas, a partir do índice dos áudios carregados, sem listar WAVs. Expanda um capítulo, selecione a pasta do personagem e use ADICIONAR TODAS COM ESTE NOME para reunir ocorrências em qualquer capítulo. SOMENTE ESTA PASTA limita à pasta escolhida e subpastas. A informação inferior mostra a quantidade de pastas com o nome e cenas com áudio/TXT. Seleções são adicionadas ao filtro atual. Pastas vazias ou sem áudios carregados não constam da árvore. Testes simulados validaram hierarquia, ausência de arquivos, nomes repetidos, confirmação e filtros; interface real não validada.


## v40 — instalação guiada e requisitos
A janela REQUISITOS foi reorganizada em VERIFICAR, INSTALAR / REPARAR, BAIXAR MODELOS e TESTAR MODELO, com seleção CPU/NVIDIA, relatório persistente, cancelamento e preparação das ferramentas de áudio. As operações demoradas usam subprocessos e uma fila para atualizar a interface; nenhuma instalação começa ao abrir a janela.

O cache não é toda a instalação: a síntese precisa de Python, OmniVoice, PyTorch e modelos. A interface em EXE já leva seu próprio Python; o mecanismo de voz usa um ambiente separado por usuário em `%LOCALAPPDATA%/Dublaskizon/runtime`. A instalação guiada usa Python 3.13.15 x64 de python.org, confere o SHA-256 publicado pelo projeto, cria um venv novo e instala OmniVoice 0.2.1 do PyPI com PyTorch/torchaudio 2.8.0 do índice oficial (CPU ou CUDA 12.8). Não remove Python da Store, não altera o PATH global e não modifica o ambiente anterior. Só ativa o novo após pip check, carregamento da CLI e teste de tensor; CUDA precisa funcionar para ativar a opção NVIDIA. Uma instalação interrompida não substitui a anterior. Ambientes antigos/incompletos são preservados em runtime; não há limpeza automática destrutiva. O Python da Store não é intrinsecamente inferior: a separação evita conflitos de versões e aliases.

Use BAIXAR MODELOS para obter o repositório completo do modelo escolhido, o tokenizer `eustlb/higgs-audio-v2-tokenizer` e, opcionalmente, `openai/whisper-large-v3-turbo`, pelo Hugging Face oficial. Whisper vem marcado porque permite transcrever o áudio de referência. BR-PT é uma adaptação publicada pelo autor edwixx; o modelo base oficial é k2-fsa/OmniVoice. Os downloads reutilizam o cache padrão ou o configurado por HF_HOME/HF_HUB_CACHE e podem ocupar vários GB. O cache simples do VoiceStudio em `%LOCALAPPDATA%/OmniVoice/hf_cache/edwixx/omnivoice-brpt-v15` também é reconhecido para a voz principal, quando contém config.json, tokenizer.json e model.safetensors. A variante `hf/_cache` é reconhecida. Pastas encontradas não são anunciadas como modelos validados. TESTAR MODELO tenta carregar voz/tokenizer/Whisper sem baixar arquivos e informa erros de memória ou dependências; não é um teste de qualidade da fala. Não há migração nem exclusão dos caches existentes.

A geração das abas utiliza automaticamente o ambiente validado. Uma variável OMNIVOICE_INFER explicitamente configurada continua tendo prioridade. Sem ambiente gerenciado, a descoberta anterior permanece disponível. VoiceStudio não é obrigatório: o módulo omnivoice-subprocess da imagem é uma opção do próprio VoiceStudio, não outro pacote de modelo. O botão correspondente abre as releases do autor, sem Google Drive nem espelhos alternativos.

Fontes consultadas:
- Python e hash do instalador: https://www.python.org/downloads/release/python-31315/
- OmniVoice: https://github.com/k2-fsa/OmniVoice e https://pypi.org/project/omnivoice/0.2.1/
- PyTorch: https://download.pytorch.org/whl/cpu/ e https://download.pytorch.org/whl/cu128/
- Modelos: https://huggingface.co/edwixx/omnivoice-brpt-v15 e https://huggingface.co/k2-fsa/OmniVoice
- VoiceStudio opcional: https://github.com/debpalash/VoiceStudio/releases
- FFmpeg: https://ffmpeg.org/download.html (o projeto distribui fontes e indica Gyan para binários Windows; o preparador existente usa Gyan). SoX: projeto oficial no SourceForge.

Windows x64 é necessário para esta instalação automática. NVIDIA precisa de driver compatível; CPU é uma opção mais lenta. Erros de DLL podem exigir Visual C++ x64 da Microsoft: https://learn.microsoft.com/pt-br/cpp/windows/latest-supported-vc-redist . Os logs ficam em runtime/logs, e o log do instalador Python em runtime/python-install.log. Reserve pelo menos 12 GB para a preparação do ambiente, além de espaço para modelos e caches. Os downloads não vêm embutidos neste ZIP. Se usar o código-fonte, instale requirements.txt para abrir/compilar a interface; os dois BATs de compilação foram atualizados, inclusive para audioop-lts no Python 3.13.

Validação desta entrega: 13 testes automatizados do assistente (subprocessos reais para saída, cancelamento, erro e timeout; instalação/download e widgets simulados), oito scripts de regressão das funcionalidades existentes, análise sintática e integridade dos ZIPs. Não foi executada instalação completa, síntese real nem inspeção visual da janela Tk neste ambiente. O executável não foi recompilado; este pacote contém o projeto atualizado e os scripts de compilação.


## v41 — pendências, progresso e atividade nas abas
A barra de REQUISITOS agora é determinada: começa vazia, avança por download/etapas concluídas sem retroceder e volta a zero quando não há operação. Não há animação indeterminada.
Na DUBLAGEM PERSONALIZADA, os arquivos já presentes aparecem com [OK] e a seleção inicial inclui só pendentes. O processamento normal pula WAVs finais já existentes, inclusive se surgirem após selecionar o lote. REDUBLAR explícito continua permitindo refazer uma cena. O OK e a seleção são atualizados por linha ao terminar, sem reconstruir toda a lista.
A aba personalizada tem barras de voz-modelo, síntese e ritmo/pausas do original, além do total de cenas. A terceira etapa é pós-processamento do original, não uma segunda clonagem nativa do OmniVoice. Clonagem + Dublagem e Revisão agora acompanham mensagens/percentuais emitidos pelo processo; o relógio da Revisão não inventa porcentagens nem previsão de término por tempo decorrido. O OUVIR CENA recebe os mesmos dados da operação vinculada, inclusive do lote personalizado e da clonagem normal. Sem saída de progresso do motor, a etapa pode permanecer no mesmo valor até a próxima mensagem: não é uma medição de utilização da GPU. Cada cena nova inicia suas próprias barras em zero.
Abas com tarefas em andamento piscam em amarelo quando estão em segundo plano. Ao selecionar a aba ou terminar a tarefa, o estilo normal volta. Abrange as operações assíncronas de clonagem, revisão, personalizada, conversores, vídeo, troca de áudio, redimensionamento e o terminal de Comandos.
Validação: 18 testes automatizados (assistente, avanço monotônico, leitura ao vivo de subprocesso, OK/seleção, pular existentes versus redublar e sinalização de abas), oito scripts de regressão e análise sintática/CRC do pacote. Widgets e síntese OmniVoice foram simulados; subprocessos de teste foram reais. Interface Tk real e geração de voz não foram validadas neste ambiente. Projeto para compilar, sem EXE recompilado.


## v42 — rolagem e disposição das barras personalizadas
Lista de cenas com barra vertical e rolagem do mouse local, sem rolar a página junto. As barras de clonagem, dublagem e ritmo ficam lado a lado em três colunas de largura igual. O total de cenas processadas usa vinho #800020 em todos os temas. Validados sintaxe, eventos de rolagem, cinco testes de progresso/pendências e integridade do ZIP; interface real não inspecionada.


## v43 — largura inicial da Revisão e pronúncia do R personalizada
A divisória da lista de áudios da Revisão recebe uma largura inicial de 30% do painel, limitada entre 320 e 440 pixels, somente após a aba ser exibida. O usuário continua livre para arrastar a divisória; o ajuste inicial não é reaplicado depois.
DUBLAGEM PERSONALIZADA agora tem PRONÚNCIA DO R com as mesmas opções da clonagem: SEM ALTERAÇÃO, R SUAVE, R NORMAL e R FORTE. A cada inicialização começa em SEM ALTERAÇÃO, sem restaurar escolha anterior. A escolha é capturada no início do lote e usada também no controlador de redublagem personalizada do OUVIR CENA, mantendo o pedido pontual de R como opção. O TXT salvo não é modificado; aplica-se a mesma transformação textual existente antes da síntese.
Verificação: ajuste inicial e preservação da divisória, seleção do R, comando de geração com transformação do texto sem modificar o TXT, cinco testes de progresso/pendências e oito scripts de regressão. Interface e síntese reais não validadas neste ambiente. Projeto para compilar; sem EXE recompilado.


## v44 — transcrever, traduzir e dublar quando faltar TXT
Na aba Clonagem + Dublagem, ative TRANSCREVER E TRADUZIR QUANDO FALTAR TXT e configure mecanismo, modelos, tradutor, idioma original/saída e CPU/CUDA. A opção começa desligada. Ativada, inclui áudios sem TXT; textos existentes e preenchidos continuam sendo usados sem nova transcrição. O idioma escolhido aplica-se aos textos gerados automaticamente.
Em Ouvir cena, o pedido para transcrever e traduzir o original fica ao lado do pedido de personagem. Redublar e Redublar com outro áudio abrem a configuração; a transcrição usa sempre o original, enquanto o modelo de voz escolhido continua sendo usado na síntese. A tradução gerada aparece no quadro de texto após a geração; o TXT principal existente é preservado.
São oferecidos faster-whisper e openai-whisper, modelos tiny/base/small/medium/large-v2/large-v3/turbo, Argos e os mesmos perfis Ollama de Gerar DUBLASKIZON V22: translategemma-local = translategemma:4b, qwen-game-local = qwen2.5:7b.
Preparação: instale primeiro o Python gerenciado pela Verificação inicial. Na configuração nova, use PREPARAR DEPENDÊNCIAS; este ambiente é separado do OmniVoice. Para TranslateGemma ou Qwen, instale e abra o Ollama pelo botão OLLAMA OFICIAL. O serviço local deve estar disponível em localhost:11434. Modelos ausentes são baixados no primeiro uso, que precisa de internet e pode demorar. Argos baixa os pares oficiais necessários quando disponíveis. CUDA depende de hardware e bibliotecas compatíveis; CPU é o padrão. Para outros idiomas, escolha um modelo de voz compatível/multilíngue; a qualidade varia com o modelo e o áudio.
Sem fala, tradução vazia ou falha do tradutor interrompem a síntese daquela cena. O lote permite cancelar. Registros ficam em revisoes/transcricoes_traducoes; traduções alternativas ficam em OUTRAS TRADUÇÕES/AUTO_<idioma>, sem sobrescrever arquivos já preenchidos. A versão nova fica preservada no registro de revisões.
Validação: 26 testes automatizados de tradução, instalação e progresso, além de oito scripts de regressão. Serviços de reconhecimento, tradução e síntese foram simulados nos testes; não houve download de modelos, inferência real nem validação visual da interface neste ambiente. Pacote de código-fonte; nenhum EXE foi recompilado.
Fontes oficiais: https://github.com/SYSTRAN/faster-whisper ; https://github.com/openai/whisper ; https://argos-translate.readthedocs.io/en/stable/ ; https://ollama.com/library/translategemma ; https://ollama.com/library/qwen2.5 ; https://docs.ollama.com/api/generate


## v45 — Python instalado e progresso da preparação
Corrigida a preparação de transcrição/tradução: não exige mais active.json de uma instalação completa do OmniVoice. Procura o Python gerenciado, o Python base dos Requisitos, instalações oficiais usuais e registradas no Windows e o executável do PATH. Valida execução, versão 3.10–3.13, 64 bits e venv antes de criar o ambiente separado. Não altera o Python encontrado nem o ambiente de dublagem. Versões incompatíveis recebem orientação explícita.
A janela tem barra de etapas concluídas e barra do arquivo baixado com MB recebidos/total. O progresso do download usa a saída raw oficial do pip; cada arquivo inicia seu próprio percentual. Durante instalação/verificação sem bytes informados não há animação fictícia. Preparação só chega a 100% depois das verificações e ativação. Modelos continuam sendo baixados no primeiro uso; estas barras acompanham a preparação das dependências nesta janela.
28 testes automatizados passaram, incluindo instalação separada sem active.json e progresso por bytes. Instalação real de dependências e interface gráfica não executadas neste ambiente. Código-fonte, sem EXE recompilado.
Referência do progresso: https://pip.pypa.io/en/stable/user_guide/#using-pip-from-your-program


## v46 — carregamento das bibliotecas CUDA no faster-whisper
O subprocesso de transcrição registra torch/lib e os diretórios bin de pacotes NVIDIA do próprio ambiente no PATH e na busca de DLLs do Windows, mantendo os handles abertos e inicializando PyTorch antes de CTranslate2. Não copia DLLs para o sistema e não precisa reinstalar Python quando as bibliotecas já estão presentes.
Se ocorrer falha de CUDA/cuBLAS/cuDNN durante carregamento ou durante iteração dos segmentos, reinicia uma vez a transcrição completa pela CPU (int8 no faster-whisper), registrando o motivo no log. Não reaproveita segmentos parciais e não faz fallback para erros não relacionados à GPU. A escolha CUDA continua preservada nas configurações; o fallback afeta apenas a transcrição da cena.
30 testes automatizados passaram. Foi verificado no ambiente instalado do usuário que cuBLAS e cuDNN carregam com a configuração corrigida e que CTranslate2 detecta uma GPU. Dublagem completa e interface gráfica não foram executadas nesta validação. Pacote de código-fonte, sem EXE recompilado.
Referência: https://github.com/SYSTRAN/faster-whisper#gpu


## v47 — Python existente nos Requisitos e início automático do Ollama
A instalação dos Requisitos procura e valida o Python 3.13 de 64 bits já instalado (pasta gerenciada, pastas oficiais usuais e Registro do Windows) antes de chamar o instalador. Assim evita o caso em que o instalador entra em manutenção, retorna sucesso e não cria o TargetDir solicitado. Cria um novo venv para as dependências; não instala pacotes no Python base. Após executar um instalador também verifica a localização real. Se não encontrar Python utilizável, apresenta erro específico com o caminho do log, sem tentar abrir um executável inexistente nem ativar ambiente incompleto.
Para TranslateGemma/Qwen, reutiliza o Ollama que já responde em localhost:11434. Se estiver fechado, localiza o executável instalado e inicia ollama serve sem terminal visível, restrito a 127.0.0.1, aguardando a API responder. Se estiver ausente, orienta a instalação oficial ou escolha de Argos. Não inicia instalação automática nem baixa modelos durante os testes. A transcrição e as configurações anteriores permanecem preservadas.
36 testes passaram, incluindo Python existente sem reinstalação, instalador que retorna sucesso sem criar Python, redescoberta da pasta e Ollama aberto/fechado/ausente. O Python 3.13.15 instalado no computador do usuário passou na verificação real de execução, 64 bits, venv e ensurepip. Instalação completa das dependências, interface gráfica e dublagem completa não foram executadas nesta validação. Código-fonte, sem EXE recompilado.
Referência Ollama: https://github.com/ollama/ollama/blob/main/docs/windows.mdx


## v48 — FFmpeg nas verificações dos Requisitos
A janela Requisitos resolve o diretório das ferramentas de áudio em todas as ações, inclusive instalação e teste do modelo, e o repassa ao ambiente dos subprocessos. FFmpeg fica acessível no PATH apenas desses processos, sem modificar o PATH do Windows. Corrige o aviso do pydub no teste quando o FFmpeg do projeto já existe.
37 testes automatizados passaram. Um teste executa um subprocesso real para verificar a resolução do executável numa pasta com espaços e a preservação do PATH do aplicativo. Os relatórios fornecidos pelo usuário confirmam instalação do ambiente, pip check sem conflitos, CUDA disponível e carregamento do modelo de voz; a geração completa de uma fala ainda não foi validada nesta etapa. Não é necessário reinstalar o ambiente ou baixar os modelos para aplicar esta correção. Código-fonte, sem EXE recompilado.


## v49 — processamento automático, downloads e tamanhos
Processamento começa em Automático: consulta a NVIDIA pelo nvidia-smi; quando disponível usa a instalação CUDA 12.8, caso contrário usa CPU. A janela mostra o nome do processador e da NVIDIA/memória detectada e permite escolher CPU AMD/Intel manualmente. A instalação ainda testa a execução real do PyTorch antes de ativar o novo ambiente. Compatibilidade do instalador: Windows x64; não há garantia de desempenho ou memória suficiente em qualquer PC.
CPU AMD Ryzen e Intel são suportadas pelo caminho CPU. GPU AMD/ROCm não foi adicionada ao instalador: os pacotes oficiais dependem da placa, sistema, versão do Python e PyTorch, e essa combinação com OmniVoice não foi validada. A janela oferece o link da matriz oficial. Não confundir o processador Ryzen com a GPU Radeon integrada. No computador do usuário foram detectados Ryzen 5 8600G/Radeon 760M e RTX 5060; automático escolheu NVIDIA.
Duas barras na Verificação inicial: etapas concluídas e download atual com bytes e MB/GB. O pip usa progresso raw após sua atualização; o Python usa Content-Length; o download dos modelos usa callbacks de bytes da API oficial Hugging Face. Uma nova transferência pode reiniciar a barra do arquivo; não existe animação fictícia. Sem tamanho total conhecido, mostra bytes recebidos e informa total desconhecido. Durante instalação sem transferência, informa que está executando/instalando. A barra geral chega a 100% apenas após conclusão.
CONSULTAR TAMANHO DOS MODELOS faz uma consulta dry-run de metadados/cache, sem baixar os modelos; requer o ambiente isolado já instalado. Mostra tamanho de cada repositório e total, quanto está no cache e quanto falta baixar. A seleção de voz e a opção Whisper determinam os repositórios consultados. Pacotes Python/OmniVoice/PyTorch têm estimativas de planejamento: CPU 1–3 GB, NVIDIA 4–7 GB, além dos modelos. Cache, versões e arquivos temporários podem alterar os valores; não são tamanhos exatos de rede nem consumo final de disco. Modelos dos tradutores e transcrição opcionais são downloads separados na primeira utilização.
40 testes automatizados passaram, incluindo reconhecimento de GPU, fallback CPU, progresso dividido em blocos de subprocesso, tamanhos desconhecidos, consulta sem download e preservação do cache. Detecção real do hardware validada. A validação visual em Tk não foi possível neste ambiente (init.tcl indisponível); a interface foi exercitada com widgets simulados. Não foi feito download de grandes modelos ou reinstalação das dependências durante esta atualização. Código-fonte, sem EXE recompilado.
Fontes oficiais: https://rocm.docs.amd.com/projects/radeon-ryzen/en/latest/docs/compatibility/compatibility.html ; https://huggingface.co/docs/huggingface_hub/guides/download ; https://pip.pypa.io/en/stable/user_guide/#using-pip-from-your-program


## v50 — transcrição/tradução, preparação reutilizável e downloads visíveis
Na Clonagem + Dublagem, a ativação da transcrição/tradução e sua configuração ficam empilhadas acima de INICIAR DUBLAGEM. Novas barras Transcrevendo e Traduzindo recebem eventos do subprocesso. Faster-whisper informa avanço dos segmentos sobre a duração; OpenAI Whisper informa frames processados; tradução Ollama informa trechos concluídos. Argos e traduções curtas podem passar de início a conclusão sem percentuais intermediários. Clonagem/referência e dublagem/síntese permanecem independentes; não se atribui avanço de clonagem antes da geração.
Na janela de configuração há um painel de processos com scroll. O modelo do mecanismo não selecionado fica desabilitado e identificado como INATIVO; o selecionado fica EM USO. Durante preparação a seleção fica bloqueada para corresponder ao serviço em execução.
PREPARAR DEPENDÊNCIAS primeiro valida o ambiente de tradução existente. Quando compatível, não reinstala Python/PyTorch e verifica/prepara somente os recursos selecionados. Faster-whisper reutiliza os arquivos locais do modelo; OpenAI Whisper verifica o checksum do arquivo; Ollama consulta os modelos instalados; Argos verifica o par de idiomas e instala apenas pacotes ausentes. Modelos ausentes agora podem ser baixados nessa preparação, com confirmação prévia e logs/progresso, em vez de esperar necessariamente a primeira dublagem. Os logs distinguem mecanismo instalado, modelo disponível, tradutor e idioma. Com Argos/origem automática, o par só pode ser verificado após detectar o idioma do áudio; isso é informado explicitamente. Ollama usa modelo multilíngue, sem pacote separado por idioma.
Na Verificação inicial, o progresso aceita pip raw e barras convencionais; informa pacotes já instalados e arquivos de cache. Reutilização aparece como disponível sem novo download. O último resultado da transferência/cache permanece visível quando a instalação termina ou passa a uma etapa sem download. Cache não é apresentado como bytes recebidos da rede. Também há progresso para o instalador Python e callbacks de modelos; etapas sem bytes informados mostram atividade textual sem inventar porcentagens.
Validação: 44 testes automatizados e oito scripts de regressão passaram. Incluem mudança de mecanismo com controles desativados, ambiente existente sem pip/venv, modelos em cache sem baixar novamente, eventos de transcrição/tradução, formatos de progresso e recursos anteriores de revisão/personalizada/conversão. Serviços e widgets foram simulados; interface real e uma nova síntese completa não foram validadas neste ambiente. Código-fonte, sem EXE recompilado.


## v50 — transcrição/tradução, preparação reutilizável e downloads visíveis
Na Clonagem + Dublagem, a ativação da transcrição/tradução e sua configuração ficam empilhadas acima de INICIAR DUBLAGEM. Novas barras Transcrevendo e Traduzindo recebem eventos do subprocesso. Faster-whisper informa avanço dos segmentos sobre a duração; OpenAI Whisper informa frames processados; tradução Ollama informa trechos concluídos. Argos e traduções curtas podem passar de início a conclusão sem percentuais intermediários. Clonagem/referência e dublagem/síntese permanecem independentes; não se atribui avanço de clonagem antes da geração.
Na janela de configuração há um painel de processos com scroll. O modelo do mecanismo não selecionado fica desabilitado e identificado como INATIVO; o selecionado fica EM USO. Durante preparação a seleção fica bloqueada para corresponder ao serviço em execução.
PREPARAR DEPENDÊNCIAS primeiro valida o ambiente de tradução existente. Quando compatível, não reinstala Python/PyTorch e verifica/prepara somente os recursos selecionados. Faster-whisper reutiliza os arquivos locais do modelo; OpenAI Whisper verifica o checksum do arquivo; Ollama consulta os modelos instalados; Argos verifica o par de idiomas e instala apenas pacotes ausentes. Modelos ausentes agora podem ser baixados nessa preparação, com confirmação prévia e logs/progresso, em vez de esperar necessariamente a primeira dublagem. Os logs distinguem mecanismo instalado, modelo disponível, tradutor e idioma. Com Argos/origem automática, o par só pode ser verificado após detectar o idioma do áudio; isso é informado explicitamente. Ollama usa modelo multilíngue, sem pacote separado por idioma.
Na Verificação inicial, o progresso aceita pip raw e barras convencionais; informa pacotes já instalados e arquivos de cache. Reutilização aparece como disponível sem novo download. O último resultado da transferência/cache permanece visível quando a instalação termina ou passa a uma etapa sem download. Cache não é apresentado como bytes recebidos da rede. Também há progresso para o instalador Python e callbacks de modelos; etapas sem bytes informados mostram atividade textual sem inventar porcentagens.
Validação: 44 testes automatizados e oito scripts de regressão passaram. Incluem mudança de mecanismo com controles desativados, ambiente existente sem pip/venv, modelos em cache sem baixar novamente, eventos de transcrição/tradução, formatos de progresso e recursos anteriores de revisão/personalizada/conversão. Serviços e widgets foram simulados; interface real e uma nova síntese completa não foram validadas neste ambiente. Código-fonte, sem EXE recompilado.


## v50 — transcrição/tradução, preparação reutilizável e downloads visíveis
Na Clonagem + Dublagem, a ativação da transcrição/tradução e sua configuração ficam empilhadas acima de INICIAR DUBLAGEM. Novas barras Transcrevendo e Traduzindo recebem eventos do subprocesso. Faster-whisper informa avanço dos segmentos sobre a duração; OpenAI Whisper informa frames processados; tradução Ollama informa trechos concluídos. Argos e traduções curtas podem passar de início a conclusão sem percentuais intermediários. Clonagem/referência e dublagem/síntese permanecem independentes; não se atribui avanço de clonagem antes da geração.
Na janela de configuração há um painel de processos com scroll. O modelo do mecanismo não selecionado fica desabilitado e identificado como INATIVO; o selecionado fica EM USO. Durante preparação a seleção fica bloqueada para corresponder ao serviço em execução.
PREPARAR DEPENDÊNCIAS primeiro valida o ambiente de tradução existente. Quando compatível, não reinstala Python/PyTorch e verifica/prepara somente os recursos selecionados. Faster-whisper reutiliza os arquivos locais do modelo; OpenAI Whisper verifica o checksum do arquivo; Ollama consulta os modelos instalados; Argos verifica o par de idiomas e instala apenas pacotes ausentes. Modelos ausentes agora podem ser baixados nessa preparação, com confirmação prévia e logs/progresso, em vez de esperar necessariamente a primeira dublagem. Os logs distinguem mecanismo instalado, modelo disponível, tradutor e idioma. Com Argos/origem automática, o par só pode ser verificado após detectar o idioma do áudio; isso é informado explicitamente. Ollama usa modelo multilíngue, sem pacote separado por idioma.
Na Verificação inicial, o progresso aceita pip raw e barras convencionais; informa pacotes já instalados e arquivos de cache. Reutilização aparece como disponível sem novo download. O último resultado da transferência/cache permanece visível quando a instalação termina ou passa a uma etapa sem download. Cache não é apresentado como bytes recebidos da rede. Também há progresso para o instalador Python e callbacks de modelos; etapas sem bytes informados mostram atividade textual sem inventar porcentagens.
Validação: 44 testes automatizados e oito scripts de regressão passaram. Incluem mudança de mecanismo com controles desativados, ambiente existente sem pip/venv, modelos em cache sem baixar novamente, eventos de transcrição/tradução, formatos de progresso e recursos anteriores de revisão/personalizada/conversão. Serviços e widgets foram simulados; interface real e uma nova síntese completa não foram validadas neste ambiente. Código-fonte, sem EXE recompilado.

## v73 — português nas Radeon RX 560/570/580/590 por DirectML
Foi acrescentado o perfil isolado **F5-TTS PT-BR DirectML — RX 500 / DirectX 12 (experimental)**. A detecção automática reconhece RX 560, RX 570, RX 580 e RX 590 e seleciona esse caminho em vez de anunciar ROCm, que não oferece suporte oficial a essas placas. O instalador usa Python 3.12 e `torch-directml` em um ambiente próprio, sem substituir CUDA, ROCm, OmniVoice ou F5-TTS Russian.

O perfil prioriza português brasileiro e exige clonagem por áudio de referência. Ele está ligado à Clonagem + Dublagem, Dublagem Personalizada, Revisão, Ouvir Cena e Dublar Parte do TXT. A preparação baixa `firstpixel/F5-TTS-pt-br`, Vocos e Whisper sob demanda, reutiliza o cache e oferece links para o modelo e para o DirectML. O teste gera uma frase curta em português quando encontra uma referência no projeto; sem referência, valida GPU e carregamento e avisa que ainda falta uma síntese real.

DirectML cobre GPUs DirectX 12 de vários fabricantes, mas o adaptador PyTorch está em manutenção e nem todos os operadores têm implementação na GPU. Por isso, cada cena tenta DirectML primeiro e repete automaticamente em CPU se o carregamento ou a síntese falhar. Em placas de 4 GB, essa queda evita perder a cena; desempenho por GPU só deve ser considerado confirmado depois que **3. TESTAR MODELO** produzir um WAV válido naquele computador.

Validação desta versão: compilação de todos os módulos e 39 testes automatizados passaram, incluindo seleção do backend, isolamento, idiomas aceitos, roteamento e fallback. Não foram baixados vários gigabytes nem houve teste numa RX 560/580 neste ambiente.

Fontes: https://github.com/microsoft/DirectML ; https://github.com/microsoft/DirectML/wiki/PyTorch-DirectML-Operator-Roadmap ; https://huggingface.co/firstpixel/F5-TTS-pt-br

## V86.74 — preparação automática e dependências travadas para RX 500
Ao detectar RX 560/570/580/590 com o modo Automático, a janela Requisitos seleciona sozinha o modelo `firstpixel/F5-TTS-pt-br` e informa os passos 1, 2 e 3. O ambiente mantém `torch-directml 0.2.5.dev240914`, PyTorch/Torchaudio 2.4.1 e agora fixa TorchCodec 0.0.3, combinação correspondente documentada pelo projeto TorchCodec. A integração desativa a rota opcional do TorchCodec antes de importar F5-TTS, evitando que DLLs de vídeo/FFmpeg incompatíveis impeçam uma geração que usa pydub/soundfile.

O teste de requisitos só considera a instalação utilizável após carregar o modelo e, quando existe referência no projeto, produzir um WAV real. Se um operador DirectML do F5-TTS falhar, a mesma cena é repetida em CPU. Isso garante continuidade funcional, embora não seja possível garantir aceleração por GPU sem executar o teste no hardware específico.


## V86.75 — hierarquia preservada na conversão de formatos
A aba CONVERTER FORMATOS registra a raiz de cada carregamento e replica toda a hierarquia em `AUDIO FORMATOS CONVERTIDOS`. Os carregamentos da Revisão e da Clonagem + Dublagem mantêm `WAV ORIGINAIS/...` e `dublado/...`; Dublagem Personalizada mantém `dublados personalizados/...`; pastas escolhidas ou arrastadas mantêm o nome da pasta raiz e suas subpastas.

A saída contém somente os arquivos convertidos. O nome-base original é preservado e o sufixo `_convertido` não é mais criado. Se o convertido já existir, ele é substituído atomicamente pela nova conversão. Se a pasta de saída apontar para o próprio arquivo de origem com a mesma extensão, a operação é recusada para proteger o original.

## V86.76 — abertura e revisão de projetos grandes

A janela principal agora é desenhada antes da indexação inicial, evitando a tela branca durante a abertura. Clonagem + Dublagem monta uma única vez o índice de WAV e TXT e a aba Revisão reutiliza esse resultado, em vez de percorrer novamente as mesmas pastas.

As listas grandes são enviadas ao Tk em blocos. Na Revisão, somente cenas aprovadas ou rejeitadas recebem formatação individual; cenas pendentes usam a cor geral da lista. Isso elimina milhares de operações de interface em projetos com 17 mil áudios. As cenas concluídas durante uma dublagem continuam entrando de forma incremental, sem nova varredura completa e sem interromper a reprodução ou uma edição em andamento.

## V86.77 — preservar o caráter da voz original

Ao lado de **Idioma da voz**, a opção **MANTER VOZ NATURAL DO ÁUDIO ORIGINAL** analisa o espectro do WAV original e aplica ao áudio dublado uma equalização moderada. Vozes de rádio, capacete e robôs conservam melhor a largura de banda e a coloração metálica da cena original. O recurso não mistura a fala original, não altera o texto e limita cada correção para evitar ruído e distorção.

A configuração fica salva para as próximas execuções. O processamento usa o FFmpeg já preparado pelo Dublaskizon e roda dentro do trabalhador da dublagem, sem bloquear a interface. Se um arquivo raro não puder ser analisado, a cena é salva normalmente sem o efeito e o motivo aparece no histórico.

## V86.92 — Texto para Fala

A nova aba `TEXTO PARA FALA` gera um WAV a partir de texto editável usando o OmniVoice instalado em `REQUISITOS`. Ela pode usar um áudio de `WAV ORIGINAIS`, um perfil oficial de Voice Design ou uma voz-modelo adicionada em `MODELOS DE VOZ PERSONALIZADOS`. As saídas ficam em `TEXTO PARA FALA`.

Em `REQUISITOS`, a opção `Incluir Texto para Fala` instala `datasets<4`, `soundfile` e `librosa` somente no ambiente gerenciado. O modelo continua sendo baixado pelo passo 2 e validado pelo passo 3. `DESINSTALAR TUDO` remove esse ambiente; as vozes pessoais do projeto são preservadas.

Os botões de expressão inserem marcadores no cursor. Antes da síntese, o programa remove os marcadores do texto falado e converte apenas os atributos que o OmniVoice aceita oficialmente, evitando que comandos como `[[EXPRESSAO:triste]]` sejam pronunciados.

## V86.91 — auditoria do EXE e manifestos sincronizados

A V86.78 e a V86.90 foram comparadas nos arquivos-fonte e dentro dos executáveis PyInstaller. O portátil V86.90 contém os 26 módulos do aplicativo e deixa fora somente 15 bibliotecas pesadas executadas pelos ambientes isolados. A redução real em relação à V86.78 é de 121.100 bytes (0,116 MB), associada à versão do NumPy e à compressão, sem perda de recurso.

O `Dublaskizon.spec` e os dois scripts Windows agora compartilham os mesmos módulos e exclusões. Foi corrigida a ausência explícita de `personalized_dubbing_tab` e `main` no compilador alternativo. Cada compilação executa `verify_frozen_build.py`, que abre o EXE final, confirma todos os módulos, rejeita bibliotecas pesadas incorporadas e mantém o limite de 120 MB.

## V86.90 — compatibilidade entre faster-whisper e PyAV 19

Corrigida a falha `got an unexpected keyword argument 'metadata_errors'` durante a transcrição. O trabalhador aplica uma adaptação local quando encontra o PyAV 19, retirando somente o argumento que essa versão removeu. Novas instalações fixam `av<19`, e **Preparar dependências** repara automaticamente ambientes existentes com a combinação incompatível.

## V86.89 — explicações das cinco ações

Cada um dos cinco quadros da Etapa 2 recebeu seu próprio botão `?`. Os balões explicam a comparação entre WAV inglês e OGG, o transporte do WAV dublado correspondente, o refinamento da segunda passagem, a seleção do candidato mais próximo, a verificação pelo MFCC mínimo e o fluxo de cópia/limpeza dos arquivos sem pares antes da Etapa 3.

## V86.88 — etapas coloridas e ajuda contextual

As três etapas da separação receberam áreas visuais próprias: azul-claro para preparar a pasta que receberá a dublagem, verde-claro para comparar/separar/filtrar e amarelo para devolver os áudios dublados às posições finais. Os botões **CANCELAR** e **ABRIR RESULTADO** ficam depois da janela de processos da Etapa 2.

Cada janela de pasta ganhou um botão `?` acima de **ADICIONAR PASTA**. Ao passar o mouse, um balão explica exatamente qual pasta deve ser arrastada. O balão mede a tela e seu próprio tamanho, abre à esquerda quando não cabe à direita e também limita a posição vertical para permanecer completamente visível.

## V86.87 — cópia e limpeza dos resultados sem pares

A Etapa 2 ganhou a quinta ação, com quadro rosa e botão vermelho. **SALVAR ÁUDIOS SEM PARES** pede uma pasta de destino e copia, com toda a hierarquia relativa, os arquivos que não pertencem a cenas contendo simultaneamente `WAV INGLES` e `WAV PT-BR`.

Após concluir a cópia, o Dublaskizon pergunta se deve manter na origem somente as cenas completas. A limpeza é opcional, preserva integralmente toda cena que tenha as duas pastas, exclui os demais arquivos e remove os diretórios que ficarem vazios. Os cinco quadros e botões compartilham a mesma grade e permanecem uniformes.

## V86.86 — preparação e devolução dos áudios

A aba **Separar áudio igual por frequência idêntica** passa a apresentar três etapas. No alto, a **Etapa 1** recebe por seleção ou arrastar e soltar uma pasta completa, mostra sua árvore e coloca cada áudio numa subpasta com o próprio nome. Ao lado, a **Etapa 3** recebe de forma independente a pasta já processada e devolve os WAV de `WAV PT-BR` para a posição original, usando o nome do OGG correspondente.

A comparação e os quatro filtros existentes formam a **Etapa 2**, abaixo das duas novas árvores. Na Etapa 3, a pasta da cena, incluindo OGG e `WAV INGLES`, somente é removida após todos os WAV PT-BR terem sido movidos. Colisões, correspondências incompletas e erros preservam a pasta inteira e aparecem no registro.

## V86.85 — analisador oculto e controles alinhados

O processo auxiliar da análise MFCC passa a usar `CREATE_NO_WINDOW` no Windows. A primeira ou a segunda passagem deixa de abrir uma janela preta do CMD durante a indexação.

Os quatro quadros de configuração e seus botões agora compartilham a mesma grade, garantindo exatamente a mesma largura em cada coluna. Os quadros superiores usam verde, lilás, amarelo e verde-água mais claros, enquanto os botões preservam as cores fortes de ação.

## V86.84 — caminhos acentuados e quatro ações independentes

Corrigida a comunicação com o analisador MFCC isolado no Windows. Caminhos com acentos, como `Só VOZ`, passam em UTF-8 completo e deixam de ser transformados em `SÃ³ VOZ`. A correção foi confirmada diretamente com um WAV do projeto Resident Evil 4 citado no relatório.

Os quatro controles receberam largura e altura uniformes, campos numéricos maiores e numeração de **1ª** a **4ª**. A segunda passagem permanece sempre disponível e pode ser executada diretamente, sem exigir a primeira passagem na mesma sessão.

## V86.83 — controles separados e verificação final por OGG

A aba **Separar áudio igual por frequência idêntica** mostra agora uma configuração da mesma cor acima de cada ação. A primeira passagem usa MFCC e tolerância de duração próprios; a segunda passagem tem seu próprio MFCC e continua sem bloquear pela duração.

O filtro anterior passou a se chamar **FILTRAR REPETIDOS OU DIFERENTES** e mantém somente o candidato mais próximo de cada OGG. O novo **FILTRAR RESULTADO FINAL** compara exclusivamente os arquivos de `WAV INGLES` com os OGG usando um MFCC mínimo configurável. Após confirmação, cada WAV inglês que não corresponde e o WAV PT-BR de mesmo nome são removidos juntos. Arquivos que não puderem ser analisados são preservados e registrados no painel de processos.

## V86.82 — monitor e retomada contra downloads travados

- Os passos **1. INSTALAR / REPARAR**, **2. BAIXAR MODELOS** e **3. TESTAR MODELO** monitoram bytes, mensagens e atividade de CPU.
- A interface avisa há quantos segundos não ocorre atividade útil e mostra quando fará a retomada.
- Arquivos grandes que avançam menos de 1 MB em quatro minutos são considerados praticamente parados.
- Um processo travado é encerrado e retomado automaticamente até duas vezes, reutilizando o cache parcial do pip e do Hugging Face.
- Após três tentativas sem avanço, o relatório informa claramente o arquivo e a causa em vez de deixar a janela parada indefinidamente.

## V86.81 — executável compacto novamente

- A análise `librosa`/MFCC foi retirada do processo principal e executa no ambiente isolado instalado por **Requisitos**.
- Um único processo persistente analisa toda a fila, evitando reiniciar Python para cada áudio.
- O build exclui explicitamente Torch, Transformers, Gradio, SciPy, librosa e outras bibliotecas externas que inflaram indevidamente o EXE.
- A compilação limpa o cache contaminado da versão anterior e rejeita automaticamente qualquer EXE acima de 120 MB.

## V86.80 — requisitos, tema e filtro final da separação

- A janela **Requisitos** oferece **Incluir análise MFCC** logo abaixo de Whisper, ativada por padrão.
- A análise é instalada dentro do ambiente isolado gerenciado e entra automaticamente no cálculo e na remoção de **DESINSTALAR TUDO**.
- A aba de separação acompanha as cores de superfície, texto, entrada, árvore, seleção e botões dos três temas.
- O botão **FILTRAR RESULTADO FINAL** conserva o WAV inglês mais próximo de cada OGG e o par PT-BR correspondente, excluindo resultados repetidos somente após confirmação.

## V86.79 — separar áudio por frequência idêntica

- Nova aba **SEPARAR ÁUDIO IGUAL POR FREQUÊNCIA IDÊNTICA**, integrada à linha superior de ferramentas.
- Três árvores visíveis aceitam pastas por seleção ou arrastar e soltar: WAV inglês, WAV português e OGG/resultado.
- A primeira passagem usa MFCC, similaridade de 0,95 e diferença máxima de duração de 0,10 segundo.
- A segunda passagem trabalha somente sobre os WAVs que restaram e remove o limite de duração.
- Os pares encontrados são movidos para `WAV INGLES` e `WAV PT-BR` ao lado do OGG correspondente, com proteção contra sobrescrita.
- O processamento ocorre em segundo plano, mostra progresso e registro, permite cancelar e preserva a interface responsiva.
- O build usa a importação dirigida do analisador MFCC e mantém o cache incremental, evitando coletar bibliotecas grandes que não são usadas pela nova aba.

## V86.78 — desinstalação dos requisitos gerenciados

A janela **Verificação inicial — requisitos do Dublaskizon** possui agora o botão vermelho **DESINSTALAR TUDO**. Antes da confirmação, o aplicativo calcula em segundo plano o espaço ocupado e mostra os diretórios que serão removidos. Após a operação, informa os GB e bytes efetivamente liberados e registra qualquer arquivo que tenha permanecido em uso.

A remoção é limitada ao runtime isolado em `AppData\\Local\\Dublaskizon`, à pasta `ferramentas_audio` criada pelo aplicativo e aos diretórios exatos dos modelos conhecidos do Dublaskizon no cache Hugging Face. Projetos, WAVs, TXT, dublagens, modelos com outros identificadores e instalações externas de Python, Ollama ou FFmpeg são preservados. A desinstalação é bloqueada enquanto uma dublagem, revisão ou conversão estiver em andamento.

</details>
