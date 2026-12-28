# Watch Faci — Downloads

Mostradores originais para relógios Wear OS. Concebidos por TheMask, inicialmente para o Xiaomi Watch 2 Pro.

## Verde Chrome
Mostrador analógico com aço cromado, verde-esmeralda, indicador de bateria e dia da semana, e modo Always-On. Sem publicidade e sem necessidade de ligação à Internet.

**Estado:** primeira APK de teste em preparação. Ainda não existe uma release validada.

## Descarregar
Quando a primeira versão estiver disponível, encontra a APK e a sua soma SHA-256 na página [Releases](https://github.com/TheMask-dev/watch-faci-downloads-/releases).

## Instalar no teu relógio
A APK é um mostrador Wear OS 4+ (API 33+), não uma aplicação Android normal para o telemóvel.

1. Descarrega a APK de uma release para o telemóvel ou PC.
2. No relógio, ativa temporariamente as opções de programador e a depuração sem fios.
3. Emparelha por ADB usando as indicações e portas apresentadas no relógio. No PC podes usar Android Platform Tools e os comandos `adb pair`, `adb connect` e `adb install`; no telemóvel utiliza uma ferramenta ADB compatível com Wear OS.
4. Mantém premido o mostrador do relógio e escolhe **Verde Chrome**.
5. Desativa a depuração após a instalação.

As versões alpha são experimentais. Não foram ainda testadas num Xiaomi real e poderão exigir desinstalação para futuras atualizações se a chave de desenvolvimento mudar.

Este repositório é apenas para distribuição de APKs autorizadas, checksums e notas de versão. Não contém o código-fonte privado.
