# Planejador de Segurança Básica no Trabalho · ARA 5690

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5690/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5690/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Segurança Básica no Trabalho logo">

**Planejador local de segurança básica no trabalho com metas, tarefas, prazos e lembretes no aparelho.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador local de segurança básica no trabalho com metas, tarefas, prazos e lembretes no aparelho. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Prazo vira número semanal: checagens de segurança restantes divididas pelas semanas do plano. Ajuste o ritmo, nunca pule a checagem que protege alguém.
- Segurança básica no trabalho é sem glamour e salva vidas: equipamento de proteção certo usado sempre, risco relatado no dia em que aparece e nenhum atalho ao redor de uma proteção.
- Progresso é informação, não pressão: uma semana de segurança mais lenta é dado para o plano, e ensaiar com calma vem antes da pressa para o prazo. Em emergência, ligue primeiro para o número local de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua casa, rotinas, saúde ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:56900> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Rotinas de segurança no trabalho planejadas** = `36.0`
- **Já feito** = `9.0`
- **Feito por semana** = `1.0`
- **Semanas do plano** = `9.0`

Saídas:

- **Falta fazer**: `27.0`
- **Necessário por semana**: `3.0`
- **Projeção no prazo**: `18.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5690 demo
Workplace Safety Basics Planner
{"agent": "ara5690", "name": "Workplace Safety Basics Planner", "inputs": [36.0, 9.0, 1.0, 9.0], "result": [27.0, 3.0, 18.0, 25.0]}
$ ./bin/ara5690 calculate 36.0 9.0 1.0 9.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5690","port":56900}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Sua casa, rotinas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Ensina só prevenção e preparo e não substitui serviços de emergência nem profissionais qualificados. Em emergência, ligue primeiro para o número local de emergência. Segurança básica no trabalho é sem glamour e salva vidas: equipamento de proteção certo usado sempre, risco relatado no dia em que aparece e nenhum atalho ao redor de uma proteção.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (56xx · Segurança & Primeiros Socorros, educativo).
