# Estrutura de pastas

```
tp2/
├── README.md
├── TP1_backlog/BACKLOG.md       # Product Backlog (Scrum)
├── TP2_app/
│   ├── src/biblioteca/
│   │   ├── models.py            # dataclasses: Livro, Utente, Emprestimo
│   │   ├── repository.py        # persistência em JSON
│   │   ├── services.py          # regras de negócio (classe Biblioteca)
│   │   ├── cli.py               # menus de consola
│   │   └── __main__.py          # python -m biblioteca
│   ├── tests/                   # testes pytest
│   ├── docs/                    # documentação do projeto
│   ├── .github/workflows/       # integração contínua
│   └── pyproject.toml
└── TP3_site/                    # site Docusaurus
```

## Arquitetura

Três camadas, com dependências num só sentido:

`cli.py` → `services.py` → `repository.py` / `models.py`

A interface não contém regras de negócio, o que permite testar tudo sem a consola.