# Cheat-sheet

## Git

| Objetivo | Comando |
|---|---|
| Ver estado | `git status` |
| Ver histórico | `git log --oneline --graph --all` |
| Criar ramo | `git checkout -b feature/US01-adicionar-livro develop` |
| Atualizar ramo | `git pull --rebase origin develop` |
| Desfazer alterações num ficheiro | `git restore <ficheiro>` |
| Guardar trabalho temporário | `git stash` / `git stash pop` |

## Testes

```bash
cd TP2_app
pip install -r requirements-dev.txt
python -m pytest
```

## Executar a aplicação

```bash
PYTHONPATH=src python -m biblioteca
```

## Gerar documentação do código

```bash
PYTHONPATH=src pdoc biblioteca -o docs_api
```