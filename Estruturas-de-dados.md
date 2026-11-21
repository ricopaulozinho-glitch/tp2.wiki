# Estruturas de dados

| Entidade | Campos principais |
|---|---|
| Livro | id, titulo, autor, isbn (único), ano, categoria, exemplares, emprestados |
| Utente | id, nome, email (único), telefone, suspenso |
| Emprestimo | id, livro_id, utente_id, data_emprestimo, data_prevista, data_devolucao, multa |

Em memória usam-se dicionários `{id: objeto}`. Os identificadores são gerados por um contador por tipo, guardado no ficheiro de dados.

As entidades são `dataclasses` Python, com métodos `to_dict()` e `from_dict()` para converter de e para JSON.