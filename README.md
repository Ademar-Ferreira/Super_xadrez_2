# 👑 Super Xadrez (Android — v2.0)

**Super Xadrez** é um aplicativo Android de estudo de aberturas, análise tática e partidas locais via **Bluetooth**, desenvolvido em **Kotlin + Jetpack Compose** com núcleo nativo em **C++17 (NDK / JNI)**.

Projetado para escalar para **mais de 500 mil partidas PGN** consumindo pouca memória RAM (~25–45 MB) graças ao mapeamento direto em disco via **POSIX `mmap`** e carregamento inteligente antes da inicialização do tabuleiro.

![Versão](https://img.shields.io/badge/Vers%C3%A3o-2.0-10B981)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![C++17](https://img.shields.io/badge/C%2B%2B-17%20NDK%2FJNI-00599C?logo=cplusplus&logoColor=white)
![Bluetooth](https://img.shields.io/badge/Multiplayer-Bluetooth%20Offline-0082FC?logo=bluetooth&logoColor=white)

---

## ✨ Novidades da Versão 2.0

* 🔵 **Multiplayer via Bluetooth (Offline):** jogue contra amigos próximos que também tenham o **Super Xadrez** instalado, sem precisar de internet.
* 🏷️ **Nick Personalizável + Placar Persistente:** cada jogador define seu apelido visível na tela e o app salva automaticamente o contador de **Vitórias × Derrotas e Empates** contra cada amigo.
* 📂 **Carregamento Antes de Iniciar:** ao abrir o app, você escolhe diretamente a **pasta** com seus `.pgn` antes de carregar o tabuleiro e o motor, economizando bateria e processamento.
* ⚙️ **Interface Limpa com Engrenagem de Configurações:** parte inferior reorganizada com apenas o essencial na tela principal; todas as opções avançadas ficam organizadas dentro do menu **⚙️**.
* ⚡ **Indexação 100% Automática:** profundidade de indexação ajustada automaticamente conforme o tamanho da base — sem configurações manuais complicadas.
* 🎨 **Identidade Visual Própria:** logo adaptativa vetorial já integrada ao app.

---

## 🎯 Modos de Jogo

| Modo | Como funciona |
|---|---|
| **Sandbox (Livre)** | Você controla Brancas e Pretas para testar ideias e variantes. A cada lance, o app avalia a jogada e mostra imediatamente a melhor resposta (via PGN e motor C++). |
| **Competitivo** | Escolha Brancas ou Pretas e enfrente o repertório real de qualquer jogador salvo nos seus PGNs (*Mais jogado*, *Melhor aproveitamento* ou *Variado*). Fora da base, o motor C++ assume. |
| **Bluetooth** | Crie uma sala ou conecte-se a um amigo pareado. Setas e dicas do motor ficam desativadas automaticamente para jogo limpo, com suporte a **Revanche** (alternando cores) e **Desistência**. |

---

## 🧩 Recursos do Tabuleiro e Análise

* **Arrastar e soltar (*Drag & Drop*)** com elevação acima do dedo para não tampar a casa de destino + modo clássico de **toque na origem e toque no destino**.
* **Animações suaves** em todos os lances, incluindo roque (`O-O` / `O-O-O`), desfazer e avançar.
* **Setas visuais (Sandbox / Competitivo):**
  * 🟢 **Verde:** melhor resposta tática pelo motor C++
  * 🔵 **Azul:** lance mais frequente nos arquivos PGN
  * 🩵 **Ciano:** motor e PGN concordam na mesma jogada
  * 🔴 **Vermelho:** erro grave (*Blunder*) ou lance com histórico ruim
* **Pausa em erros graves:** alerta antes de confirmar um *blunder* ($\ge 2.0$ peões) no modo competitivo, permitindo desfazer ou manter o lance.
* **Regras oficiais completas:** Xeque-mate, Afogamento, **Empate por Tripla Repetição** (com aviso prévio na 2ª repetição), Regra dos 50 lances e Material Insuficiente.
* **Motor C++17 integrado:** busca *Negamax* com poda *Alfa-Beta*, *Quiescence Search*, ordenação *MVV-LVA* e Tabela de Transposição fixa de ~4 MB (*Rápido*, *Equilibrado* e *Forte*).

---

## 📲 Instalação (APK)

1. Baixe o arquivo **`.apk`** na aba [**Releases**](../../releases) deste repositório.
2. No celular Android (**8.0 ou superior**), toque no arquivo baixado.
3. Caso solicitado, habilite **"Instalar apps desconhecidos"** para o navegador ou gerenciador de arquivos.
4. Conclua a instalação e abra o **Super Xadrez**.

---

## 📂 Como Carregar Suas Partidas (PGNs)

1. Na primeira abertura, informe seu **Nick** e toque em **Selecionar Pasta com PGNs**.
2. Escolha a pasta do celular onde estão seus arquivos `.pgn` (exportados do Chess.com, Lichess ou bases públicas).
3. O app indexa os arquivos automaticamente antes de entrar no tabuleiro. Nas próximas aberturas, o cache binário abre instantaneamente via `mmap`.

> **💡 Dica para bases gigantes (500 mil+ partidas):** o formato binário do índice é compatível com a versão Desktop em C++. Você pode indexar a base no PC e colocar os 4 arquivos gerados (`xadrez_global.idx`, `xadrez_players.idx`, `xadrez_players.dat` e `xadrez_files.dat`) dentro da pasta escolhida no celular para abrir tudo em milissegundos.

Para trocar a pasta a qualquer momento, toque na **⚙️ Engrenagem** no canto superior direito → **Trocar Pasta PGN**.

---

## 🔵 Como Jogar via Bluetooth com um Amigo

1. Pareie os dois celulares uma única vez nas configurações de Bluetooth do Android (ambos precisam ter o **Super Xadrez** instalado).
2. Abra o app nos dois aparelhos e toque na aba **Bluetooth** (ou no ícone de Bluetooth no topo).
3. **Celular 1:** toque em **Criar Sala (Aguardar Amigo)**.
4. **Celular 2:** toque no aparelho do amigo na lista de **Amigos pareados**.
5. Os nicks e o placar (`SeuNick  0 × 0  AmigoNick`) aparecem no topo e a partida já começa sincronizada.

---

## 🏗️ Estrutura do Projeto

```text
SuperXadrezAndroid/
└── app/src/main/
    ├── cpp/
    │   ├── chess_core.hpp          # Regras do xadrez, Zobrist Hash 64-bit e motor tático C++
    │   ├── pgn_index.hpp           # Parser PGN em streaming, profundidade automática e POSIX mmap
    │   ├── native_bridge.cpp       # Camada JNI ligando Kotlin ao núcleo C++17
    │   └── CMakeLists.txt          # Build nativo (-O3) para arm64-v8a, armeabi-v7a e x86_64
    ├── res/
    │   ├── drawable/               # Logo vetorial adaptativa (foreground e background)
    │   └── mipmap-anydpi-v26/      # Ícone oficial do aplicativo (ic_launcher)
    └── java/com/superxadrez/app/
        ├── MainActivity.kt         # Tela inicial de pasta, tela limpa, modal ⚙️ e sala Bluetooth
        ├── ChessViewModel.kt       # Estado reativo, sync de pasta, modos e placar Bluetooth
        ├── BluetoothChessManager.kt # Comunicação RFCOMM Bluetooth (host/cliente)
        ├── NativeBridge.kt         # Declarações external JNI e modelos de dados
        └── ui/
            ├── ChessBoardView.kt   # Tabuleiro em Canvas (drag-and-drop, animações, setas, eval bar)
            └── Theme.kt            # Tema escuro Material 3
