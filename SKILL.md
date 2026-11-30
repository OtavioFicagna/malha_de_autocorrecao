---
name: mutation-loop
description: Executa a malha de autocorreção de testes guiada por mutação para um módulo de backend/app/utils — o agente test-writer gera ou reforça testes, o mutmut mede, e os mutantes sobreviventes voltam ao agente até a meta ou um critério de parada. Modo experimento (suíte do zero) ou manutenção (suíte existente).
argument-hint: <app/utils/modulo.py> [execucao | --manutencao]
disable-model-invocation: true
---

# Malha de mutação

Você é o **orquestrador**. Quem escreve testes é o subagente `test-writer`; quem
mede e decide quando parar é o script `scripts.mutation`. Você só executa os
passos abaixo, na ordem, e repassa informações entre eles.

Regras para você:
- Nunca edite, crie ou apague arquivos de teste, nem `tests/mutation/*.json`. Só o `test-writer` edita testes.
- Nunca decida sozinho se o ciclo para: obedeça ao campo `parar` do script.
- Rode os comandos **exatamente** como escritos (um por chamada; são os liberados em `.claude/settings.json`).
- Não faça commit.
- Se um comando for **negado** ou falhar por permissão: **pare imediatamente** e
  relate ao usuário o comando e a mensagem. Nunca tente variações, caminhos
  absolutos, outro Python, nem crie scripts para contornar a negação.

## Entrada

`$ARGUMENTS` = `<MODULO> [EXECUCAO | --manutencao]`
- `MODULO`: caminho como `app/utils/teste_t_util.py`.
- `ARQUIVO_TESTE` = `tests/unit/utils/test_<nome do módulo>.py`
  (ex.: `app/utils/teste_t_util.py` → `tests/unit/utils/test_teste_t_util.py`).
- **Modo** e `ALVO` (texto que entra nos comandos abaixo):
  - segundo argumento `--manutencao` → **modo manutenção**, `ALVO` = `--manutencao`.
    Reforça uma suíte que já existe (ex.: depois de alterar o módulo).
  - caso contrário → **modo experimento**, `EXECUCAO` = segundo argumento
    (padrão `1`) e `ALVO` = `--execucao EXECUCAO`. Gera a suíte do zero
    (a iteração 0 é a condição C1).

## Passo 1 — preparar

```sh
cd backend && venv/bin/python -m scripts.mutation preparar MODULO ALVO
```

Se falhar (exit ≠ 0), mostre o erro ao usuário e **pare**.

## Passo 2 — iteração 0

`n = 0`.

- **Modo experimento:** chame o subagente `test-writer` com **exatamente** este
  texto (substitua só os campos entre chaves) e depois siga para o Passo 3:

  ```
  Escreva testes unitários para o módulo backend/{MODULO}.
  Arquivo de destino: backend/{ARQUIVO_TESTE}.
  Siga as suas regras de oráculo e de escrita.
  ```

- **Modo manutenção:** **não** chame o agente; a iteração 0 apenas mede a suíte
  existente. Pule direto para o Passo 4.

## Passo 3 — registrar o uso do agente

O resultado da ferramenta de subagente costuma terminar com um bloco de uso
(`total_tokens`, `tool_uses`, `duration_ms`). Repasse o que existir; omita as
opções que não aparecerem. O modelo é lido pelo próprio script do
frontmatter do `test-writer`; não o informe.

```sh
cd backend && venv/bin/python -m scripts.mutation registrar-agente MODULO ALVO --iteracao n --tokens T --tool-uses U --duracao-ms D
```

## Passo 4 — medir

```sh
cd backend && venv/bin/python -m scripts.mutation medir MODULO ALVO --iteracao n --meta 1.0
```

(`--meta 1.0`: o ciclo só para por meta quando não sobra nenhum mutante não
detectado; os 80 % valem só para o portão de CI.)

A última linha da saída é um JSON com `score`, `branches`, `parar`, `motivo` e
`feedback_md`. Se o comando falhar (exit ≠ 0), mostre o erro e vá para o Passo 6.

Informe ao usuário em uma linha: `iteração n: score X, branches Y, não detectados Z`.

## Passo 5 — decidir

- `parar` = `true` → vá para o Passo 6.
- `parar` = `false` → `n = n + 1` e chame uma **instância nova** do `test-writer`
  com exatamente:

  ```
  Os testes de backend/{ARQUIVO_TESTE} para o módulo backend/{MODULO} foram avaliados.
  Leia o feedback em backend/{FEEDBACK_MD} e reforce os testes conforme ele pede.
  Siga as suas regras de oráculo e de escrita.
  ```

  Depois volte ao Passo 3.

## Passo 6 — resumo

```sh
cd backend && venv/bin/python -m scripts.mutation resumo MODULO ALVO
```

Mostre ao usuário:
1. a tabela do `resumo.md` (score e branches por iteração; no modo experimento a
   iteração 0 é a C1; no modo manutenção é a suíte como estava antes do ciclo);
2. o motivo da parada;
3. o que precisa de revisão humana: equivalentes propostos (preencher `revisor`
   em `backend/tests/mutation/equivalentes.json`), testes `xfail` de possível
   defeito e equivalentes obsoletos;
4. o caminho do `resumo.md`;
5. o lembrete: revisar o diff dos testes antes do commit;
6. **só no modo manutenção:** se o score final for diferente do baseline do
   módulo, sugerir `cd backend && venv/bin/python -m scripts.mutation baseline atualizar MODULO`
   (e, se o score caiu, justificar no PR).
