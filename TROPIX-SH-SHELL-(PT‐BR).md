# TROPIX SH SHELL

## Visao geral

O `sh` do Tropix e um shell simples, interativo e orientado a scripts.
Ele usa um parser proprio, historico interno e um conjunto pequeno de
funcoes internas. O codigo esta em `cmd/sh/src/`.

Pontos visiveis no codigo:
- PS1/PS2, PATH e arquivos de inicio (`.profile`, `/etc/.profile`, `.logout`).
- Historico em memoria, com tamanho configuravel via `HIST`.
- Entrada interativa e execucao de comandos externos via `execvp`.

## Historico

O shell possui historico interno (sem readline). Para uso rapido:
- seta para cima: navega pelo historico (seta para baixo volta).
- comandos internos: `h` (lista), `eh` (edita), `gh` (seleciona), `xh` (executa).
- tamanho do historico: variavel `HIST`.

## Terminal e stty

O Tropix possui paginacao de saida no terminal. Se a opcao `page` estiver
maior que 0, a tela pausa apos N linhas e parece que o shell “travou”.

**Recomendacao:** desligar a paginacao:
```sh
stty page 0
```

Isso evita travamentos aparentes em comandos que geram muitas linhas
(por exemplo, `ls -la`, `ps`, `dmesg`).

Outros comandos uteis:
```sh
stty -a      # mostra o estado atual
stty std     # restaura padroes do Tropix
stty sane    # restaura padroes “seguros”
```

Se a saida “pausar”, use `^Q` para continuar e `^S` para pausar.

## Futuro

Ha interesse em:
- integrar `readline` ao `sh`;
- verificar o estado do port de `bash` 1.x;
- eventualmente reescrever o `sh` como exercicio.
