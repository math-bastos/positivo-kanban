# Positivo · Projeto Splithub — quadro das frentes

Kanban das frentes do projeto (Splithub Middleware, Add-on SAP e Tax-rs).

- **Link do quadro:** https://math-bastos.github.io/positivo-kanban/
- **Dados:** `kanban.json`. Cada mudança feita no quadro vira um commit neste arquivo, com o nome de quem mudou — o histórico completo está em [commits de kanban.json](https://github.com/math-bastos/positivo-kanban/commits/main/kanban.json).

## Como editar

Qualquer pessoa com o link vê o quadro. Para mudar:

1. Peça ao dono (@math-bastos) para te adicionar como **colaborador** deste repositório e aceite o convite.
2. No quadro, clique em **Conectar para editar** e cole um token do GitHub (classic, escopo `public_repo`) — a janela traz o link pronto para criar.
3. O token fica só no seu navegador. Mudanças são salvas em ~1 s; o quadro dos outros se atualiza em até 20 s.

Se duas pessoas mudarem ao mesmo tempo, o quadro junta as mudanças cartão a cartão; se as duas mexerem no **mesmo** cartão, vale a última.

## Código

`index.html` é a página inteira (HTML, CSS e JS). Uma cópia igual fica no repositório do projeto, em `docs/gestao/Kanban-Frentes/Kanban-Frentes.html`.