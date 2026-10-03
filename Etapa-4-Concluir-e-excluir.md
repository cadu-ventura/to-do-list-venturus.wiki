# Etapa 4 - Concluir e excluir tarefas

**Commit:** [Etapa 4 - concluir e excluir tarefas](https://github.com/cadu-ventura/to-do-list-venturus/commit/cc9ff36)

## Objetivo
Poder marcar uma tarefa como concluída e apagar tarefas.

## O que foi feito
- **Clicar na tarefa** troca ela de coluna (Pendentes <-> Concluídas). Na coluna Concluídas ela fica riscada.
- Cada tarefa ganhou um **botão X** que apaga a tarefa.
- Criamos a função `moverPara`, que faz tudo de uma vez: move a tarefa, risca (ou tira o risco) e atualiza os contadores.
```js
function moverPara(item, coluna) {
  coluna.appendChild(item);
  if (coluna == concluidas) {
    item.classList.add("feita");
  } else {
    item.classList.remove("feita");
  }
  atualizarContadores();
}
```

## Escolhas
- A função `moverPara` evita repetir código: ela é usada ao criar, ao clicar e (na próxima etapa) ao arrastar.
- No botão X usamos `evento.stopPropagation()`. Como o X fica dentro da tarefa, sem isso clicar no X também trocaria a tarefa de coluna.

[< Anterior](Etapa-3-Adicionar-tarefas) | [Próxima: Etapa 5 >](Etapa-5-Arrastar-e-soltar)
