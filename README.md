# The Writing Room — recursos complementares

Pacotes **opcionais** que o programa The Writing Room baixa somente quando a autora pede (botões “Baixar revisão avançada” e “Baixar Wikcionário”). O programa confere a assinatura SHA-256 de cada pacote antes de instalar e funciona inteiramente no computador: nenhum texto é enviado pela internet.

Este repositório contém apenas esses pacotes e os avisos de licença deles. O código do The Writing Room não faz parte daqui.

| Pacote | Release | Conteúdo | Licenças |
|---|---|---|---|
| `twr-languagetool-6.8-win-x64.zip`, `twr-languagetool-6.8-linux-x64.zip` | `languagetool-6.8` | LanguageTool 6.8 (só português), runtime Java OpenJDK 25 (via jdk4py) e um pequeno adaptador | LanguageTool: LGPL 2.1 ou posterior · OpenJDK: GPLv2 com Classpath Exception |
| `twr-wikcionario-pt.zip` | `wikcionario-2026-12-01` | Verbetes em português do Wikcionário (dump de 2026-12-01), extraídos com o Wiktextract | Dados: CC BY-SA 4.0 (colaboradores do Wikcionário) · Wiktextract: MIT |

## Código-fonte dos componentes de terceiros

- LanguageTool 6.8: https://github.com/languagetool-org/languagetool/tree/v6.8
- OpenJDK 25 (atualizações): https://github.com/openjdk/jdk25u — distribuído pelo pacote jdk4py: https://github.com/activeviam/jdk4py
- Wiktextract: https://github.com/tatuylonen/wiktextract — dados de origem: https://kaikki.org/ptwiktionary/

Se você precisar do código-fonte exato de alguma dessas versões em outro formato, abra uma *issue* neste repositório.

## Wikcionário — atribuição e alterações

Conteúdo dos colaboradores do Wikcionário (https://pt.wiktionary.org), licenciado sob CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.pt_BR). Alterações feitas pelo The Writing Room: só verbetes em português; formas flexionadas retiradas; definições com marcação residual retiradas; sinônimos e antônimos não reconhecidos pelo corretor pt-BR (e que não são verbetes) retirados; nomes próprios como sinônimo de palavra comum retirados; remissões (“ver X”) guardadas como remissão. Nenhum texto foi reescrito. Os dados continuam sob CC BY-SA 4.0.
