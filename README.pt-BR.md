# Cronista de Escape Room Caseiro · ARA 4577

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4577/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4577/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Escape Room Caseiro logo">

**Cronista de escape room caseiro com linha do tempo, marcos, anotações e retrospectiva.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Cronista de escape room caseiro com linha do tempo, marcos, anotações e retrospectiva. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Escreva a história enquanto está quente: quem jogou, o ponto de virada e a frase que todos repetirão por anos.
- Escape room caseiro são três boas fechaduras e uma história: teste cada pista com um amigo antes da festa e sempre tenha escada de dicas.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, e a mesa é para as pessoas primeiro.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus jogos ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:45770> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Memórias a registrar (montagens de escape room)** = `34.0`
- **Já registradas** = `8.5`
- **Registradas por semana** = `3.0`
- **Semanas da retrospectiva** = `6.0`

Saídas:

- **Falta registrar**: `25.5`
- **Necessário por semana**: `4.25`
- **Projeção de registradas**: `26.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4577 demo
Home Escape Room Chronicler
{"agent": "ara4577", "name": "Home Escape Room Chronicler", "inputs": [34.0, 8.5, 3.0, 6.0], "result": [25.5, 4.25, 26.5, 25.0]}
$ ./bin/ara4577 calculate 34.0 8.5 3.0 6.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4577","port":45770}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados de jogo nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem apostas e sem dinheiro real, sem contas e sem rastreamento. O conteúdo de dados e sorte ensina só probabilidade e nunca recomenda aposta. Escape room caseiro são três boas fechaduras e uma história: teste cada pista com um amigo antes da festa e sempre tenha escada de dicas.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (45xx · Jogos de Tabuleiro, RPG & Jogos Analógicos).
