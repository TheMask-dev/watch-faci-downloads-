# Verde Chrome Custom — Prestige Collection v0.6.0-alpha.1

Wear OS 4+ / WFF 1. Atualiza por cima da v0.5 com o mesmo pacote/certificado.

- 18 fundos: os 12 anteriores + Emerald Royal (malaquite), Midnight Galaxy (aventurina), White Pearl (nácar), Ruby Edition, Heritage 1965 e Mechanical X.
- Tema rápido: Personalizado, 5 temas Atelier, 6 Prestige, Desportivo, Noturno. Os temas Prestige também escolhem forma dos ponteiros e índices, mantendo opções manuais disponíveis no modo Personalizado.
- Índices: traços, romanos, árabes, pontos, desportivo; 6 acabamentos independentes de marcadores, 6 cores de inscrições e 5 aros de submostradores.
- Reflexo de safira opcional em 2 níveis. Mecanismo ilustrativo com 4 engrenagens, estático/animado (1 atualização por segundo), automático no Mechanical X; oculto no AOD e nos temas Sport/Night.
- 8 layouts de submostradores, incluindo passos e progresso reais, pulso do relógio (travessão quando indisponível), passos+bateria, pulso+widget. Modo desportivo seleciona passos+pulso. Noturno usa fundo preto e lume azul.
- Mostrador inferior: oculto, Lua aproximada, mostrador analógico 24h, segundo fuso real (12 cidades/fusos IANA), widget extra nativo. A temperatura/meteorologia depende do fornecedor de dados instalado no relógio.
- Mantém configurações antigas e respectivos IDs; 20 definições nativas, limite WFF 1. A assinatura de texto livre usa a aplicação auxiliar Watch Faci Signature, publicada nesta pasta.
- Imagens de prova são composições dos assets reais, com dados ilustrativos, não fotografias do hardware.

Validação: 9 691 verificações parametrizadas + checks estruturais, validador WFF 1 oficial PASS, AAPT2, zipalign e apksigner PASS. Principal APK sem DEX e sem INTERNET. 6 816 694 bytes. Teste físico no Xiaomi ainda necessário; não foram medidos consumo/memória real.

SHA-256: 18d455b29a81ef8391ee2686c6d7ad9a407582842488197d120edcc945e05dc4

## Assinatura personalizada (APK opcional)
- [Descarregar aplicação auxiliar](Watch-Faci-Signature-0.1.0-alpha.1.apk). Instalar as duas APKs no relógio pelo GeminiMan/ADB, e não no telemóvel.
- Manter premido o mostrador > Personalizar > Assinatura > Widget de texto personalizado. No editor de complicações, escolher o slot superior Assinatura personalizada e o fornecedor **Watch Faci Signature / Assinatura Watch Faci**. Abrir o formulário, escrever até 18 caracteres e guardar. Após seleção, tocar no texto para editar novamente, se o sistema encaminhar a ação de toque.
- Aplicação auxiliar independente (package eu.themaskgm.watchfaci.signature), sem INTERNET, guarda texto localmente por instância; API 33+, versão 0.1.0-alpha.1. Gradle release compilou, zipalign/apksigner verificados; 8 asserções JVM de normalização/chaves aprovadas. Lint completo e teste real no Xiaomi ainda pendentes.
- SHA-256 auxiliar: dfd61fb0ddd17023751ab0679f6faac876f5cd07d1d746402819f0f6fc9aa3bf
