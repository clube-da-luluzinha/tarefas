# tarefas

Tarefas dos trabalhos em grupo de Clara, Júlia e Amanda. Cada tarefa é uma issue deste repositório, e o quadro fica no projeto **[Trabalhos em grupo](https://github.com/orgs/clube-da-luluzinha/projects)**.

## Criar uma tarefa

1. **New issue** aqui no `tarefas` (mesmo que seja de código).
2. Preencha o título, o responsável (**Assignees**) e a etiqueta da matéria (**PCID**, **Visão** ou **Redes**).
3. A issue entra sozinha no projeto. Lá, preencha **Status**, **Início** e **Prazo**.

## Status

`A fazer` → `Em andamento` → `Revisão` → `Feito`

Fechar a issue manda a tarefa para **Feito**, e mover a tarefa para **Feito** no quadro fecha a issue.

## Ligar um PR a uma tarefa

Na descrição do PR, no repositório de código, escreva:

```
Closes clube-da-luluzinha/tarefas#17
```

- Com `Closes`, a issue fecha quando o PR é mergeado na `main`.
- Para só ligar, sem fechar (PR parcial), use `Refs clube-da-luluzinha/tarefas#17`.
- O número é o que aparece ao lado do título da issue.

O `engg64-pose` já tem um template de PR com essa linha. Só falta completar o número.
