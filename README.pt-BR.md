# 📓 ARA 4466 · Organizador · Diário de leitura

[![CI](https://github.com/allyxzs/ara4466/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4466/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara4466/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara4466/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara4466/)

## Sobre
Agent local-first e trilíngue para **Diário de leitura** no papel de **Organizador**. Organize convidados, confirmações, mesas e responsabilidades.

- 📓 Registro diário
- 📓 Registro de humor
- 📓 Coleção de citações
- 📓 Resumo do mês

## Print
![ARA 4466 screenshot](docs/screenshot.png)

## Demonstração
![ARA 4466 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador.

## Privacidade e limites
Tudo roda localmente: os dados ficam no seu navegador (localStorage), sem contas e sem rastreamento. Ferramenta educativa: não reproduz textos protegidos além de citações breves que você mesmo adicionar.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara4466.cr` with specs in `spec/ara4466_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
