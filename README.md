# Conversor CDR para versões antigas

Converte arquivos `.cdr` do CorelDRAW 2025 (versão 26) e 2022/2023 (versão 24) para versões mais antigas, **sem precisar do CorelDRAW**. Roda inteiro no navegador: o arquivo não sai do computador.

| Destino | Abre no |
|---|---|
| Versão 24 | CorelDRAW 2022 e 2023 |
| Versão 20 | CorelDRAW 2018, 2019, 2020 e 2021 |

## Como usar

Abra o `index.html` no navegador (ou a página do GitHub Pages), arraste o arquivo, escolha a versão e clique em **Converter**.

> Experimental. Guarde sempre o arquivo original.

## Como funciona

Um `.cdr` moderno é um pacote `.zip`. O desenho fica em `content/root.dat` (um índice no formato RIFF) e em `content/data/*.dat` (os blocos de dados). O índice guarda, para cada bloco, em qual arquivo ele está, o tamanho e a posição.

O mesmo desenho foi salvo pelo CorelDRAW nas versões 26, 24 e 20, e os arquivos foram comparados. O que o conversor faz:

| Parte | Mudança |
|---|---|
| `root.dat` | Letra da versão (`CDRT` → `CDRP`/`CDRL`), blocos `fver` e `vrsn`, e todos os tamanhos e posições recalculados |
| Blocos `loda` (objetos) | Remove `font_axes` do estilo em JSON e reescreve a tabela de deslocamentos |
| Blocos `txsm` (texto) | Versão interna 14 → 13, remove `font_axes`, adiciona `bulletFirstCharIndent`, remove 4 bytes finais |
| Bloco `mcfg` (configuração do documento) | Cabeçalho 2100 → 1300 e reinsere dois trechos de valores padrão que a versão 20 espera (`ferramentas/mcfg_tmpl.hex`) |
| `styles/document.cdss` | Versão e remoção dos campos de listas com vários níveis e de `font_axes` |
| `META-INF/metadata.xml` | `CoreVersion` e `DocFormatterId` |

De 26 para 24 só muda o cabeçalho de versão.

No teste, o resultado ficou idêntico ao arquivo salvo pelo próprio Corel, exceto por bytes que o Corel preenche de forma aleatória (ponteiros de memória nos blocos `txtj` e em `embed/embedding0`, e o GUID da paleta).

## Estrutura

- `index.html`: a página pronta, com o JSZip 3.10.1 (MIT) embutido, para funcionar sem internet
- `src/core.js`: o núcleo do conversor (o mesmo código que está dentro do `index.html`)
- `ferramentas/convert.py`: versão de referência em Python, usada para validar
- `ferramentas/cdrlib.py`: leitura do índice RIFF

## Limites conhecidos

- Testado com formas, cores e texto simples. Efeitos, bitmaps, lentes, degradês e PowerClip ainda não foram testados.
- O bloco `mcfg` é tratado em posições fixas. Se o Corel mudar esse bloco, aparece um aviso.
- A versão 25 (CorelDRAW 2024) ainda não foi testada com um arquivo real.

## Como ajudar

Abra um issue com **o mesmo desenho simples salvo em duas versões** (por exemplo, 26 e 22). Cada par de arquivos mostra exatamente o que muda entre as versões.

CorelDRAW é marca registrada do seu fabricante. Este projeto é independente e não tem ligação com a empresa.
