# Plugins do ConstructCraft

[English](README.md)

O índice comunitário de plugins do [ConstructCraft](https://github.com/francisreboucas/constructcraft). Um plugin é uma pasta com um manifesto `plugin.toml` e código Lua que acrescenta comandos ao ConstructCraft. Os comandos dele funcionam como os nativos: no aplicativo, com `ccad run`, em scripts e para agentes de IA via MCP. Como escrever um está no [guia de automação](https://github.com/francisreboucas/constructcraft/blob/main/docs/automacao.md#plugins) do ConstructCraft.

Este repositório não guarda o código dos plugins. Cada plugin fica no repositório do seu autor, e este índice o lista: um arquivo por plugin em [`plugins/`](plugins), com de onde baixar cada versão e o checksum SHA-256 dela. O [`index.json`](index.json) reúne todos para o ConstructCraft ler e é regenerado automaticamente quando uma entrada muda:

```
https://raw.githubusercontent.com/francisreboucas/constructcraft-plugins/main/index.json
```

Veja os plugins em **[marketplace.constructcraft.net](https://marketplace.constructcraft.net)**.

## Instalando um plugin

Enquanto o gerenciador de plugins do ConstructCraft não lê este índice, baixe o arquivo do plugin indicado na entrada, confira o checksum, descompacte numa pasta e carregue-o:

```sh
ccad --plugins /caminho/para/plugins plugins     # lista o que carregou
ccad --plugins /caminho/para/plugins run <plugin>__<comando> chave=valor
```

Os plugins rodam em sandbox: só chegam ao projeto pelos comandos do ConstructCraft, não acessam arquivos nem a rede e têm limites de instruções e de memória. Um plugin só lê ou grava qualquer arquivo se pedir a permissão `files`; com a API de plugins 2, ele pode receber apenas o arquivo que você escolher. Só roda um programa externo, como um simulador, com a permissão `tools`, e apenas um que você aprove e configure. Com a API de plugins 3, só acessa a rede com a permissão `network`, que você libera plugin a plugin, e apenas os hosts que ele lista. Mesmo assim, examine um plugin antes de instalá-lo: o índice verifica as entradas, não o que os plugins fazem.

## Enviando um plugin

Abra um pull request que acrescente `plugins/<id>.toml`. O [CONTRIBUTING.md](CONTRIBUTING.md) descreve a entrada, o arquivo compactado e as verificações (em inglês).

## Organização

| | |
|---|---|
| `plugins/<id>.toml` | uma entrada por plugin, escrita pelo autor |
| `index.json` | todas as entradas num arquivo (gerado; não edite) |
| `site/` | o site do marketplace, publicado no GitHub Pages com um `index.json` atualizado |
| `scripts/index.py` | verifica entradas e arquivos, gera o `index.json` (Python 3.11+, só a biblioteca padrão) |
| `tests/` | testes do verificador |

## Licença

O índice (entradas, scripts e documentação) está sob a [Licença MIT](LICENSE). Cada plugin mantém a sua própria licença, indicada na entrada dele.
