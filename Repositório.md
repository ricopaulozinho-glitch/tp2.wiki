# Repositório

## Clonar

```bash
git clone https://github.com/ricopaulozinho-glitch/tp2.git
cd tp2/TP2_app
```

## Estrutura de ramos

| Ramo | Finalidade |
|---|---|
| `main` | Versão estável, recebe merges de `develop` no fim de cada sprint |
| `develop` | Integração do trabalho da equipa |
| `feature/US##-descricao` | Uma user story (ex.: `feature/US16-emprestar-livro`) |
| `fix/descricao` | Correção de erros |
| `docs/descricao` | Documentação |

## Políticas de desenvolvimento

1. Ninguém faz *push* direto para `main` ou `develop`.
2. Todo o merge passa por *pull request* com pelo menos 1 revisão.
3. Os testes (`python -m pytest`) têm de passar antes do merge.
4. Cada issue do GitHub corresponde a uma user story do backlog.
5. Apagar o ramo `feature/*` depois do merge.

## Convenção de commits

`tipo(US##): descrição curta no imperativo`

Tipos: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`.