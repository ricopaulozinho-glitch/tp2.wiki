# Base de dados

Não é usada base de dados. A persistência é feita num único ficheiro JSON, `dados/biblioteca.json`, criado automaticamente.

A gravação é **atómica**: escreve-se primeiro para um ficheiro temporário e só depois se substitui o original (`os.replace`), para nunca ficar um ficheiro a meio.

Migração para SQLite prevista no backlog (US46).