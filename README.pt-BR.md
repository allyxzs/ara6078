# Cronista de Trabalho e Renda na Cidade · ARA 6078

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6078/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6078/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Trabalho e Renda na Cidade logo">

**Diário de bicos e trabalhos por dia.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Diário de bicos e trabalhos por dia. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Anote cliente, tarefa, horas e valor no mesmo dia: diário de bicos é prova de renda, memória de preços e mapa de quem chama de novo.
- Anote quem pagou em dia e quem sumiu — o diário vira, quietinho, seu melhor filtro de clientes.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60780> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Dias de trabalho a anotar no diário** = `60.0`
- **Dias já anotados** = `25.0`
- **Dias anotados por semana** = `5.0`
- **Semanas do diário** = `6.0`

Saídas:

- **Falta anotar**: `35.0`
- **Necessário por semana**: `5.83`
- **Projeção de anotados**: `55.0`
- **Progresso até aqui (%)**: `41.67`

```console
$ ./bin/ara6078 demo
Cronista de Trabalho e Renda na Cidade
{"agent": "ara6078", "name": "City Work & Income Chronicler", "inputs": [60.0, 25.0, 5.0, 6.0], "result": [35.0, 5.83, 55.0, 41.67]}
$ ./bin/ara6078 calculate 60.0 25.0 5.0 6.0 1
```

![Número principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6078","port":60780}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números. Rota desconhecida responde JSON 404, método errado em rota conhecida JSON 405, entrada inválida JSON 400.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, e nenhum dado de renda ou de busca de trabalho sai deste aparelho. Não garante emprego nem renda e não é recomendação financeira personalizada; os números são suas próprias estimativas. Anote quem pagou em dia e quem sumiu — o diário vira, quietinho, seu melhor filtro de clientes.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de variante, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
