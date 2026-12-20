# WordPress – Ficha 6 (Engenharia de Software)

Site WordPress com o CV de Rodrigo Cristóvão, a correr em contentores Docker
(WordPress + MySQL + phpMyAdmin), orquestrados com Docker Compose.

## Estrutura

```
WordPress/
|-- docker-compose.yml
|-- .env                 <- passwords usadas pelo docker-compose.yml
|-- db/
|   `-- backup.sql       <- mysqldump da base de dados "wordpress"
|-- wp-content/          <- temas, plugins e uploads
`-- README.md
```

## Como executar

```
docker compose up -d
```

Na primeira execução (volume `db_data` vazio), o MySQL importa automaticamente
`db/backup.sql`, por isso o site aparece já com o conteúdo do CV.

## Acessos

| Serviço     | URL                          | Utilizador | Password  |
|-------------|------------------------------|------------|-----------|
| WordPress   | http://localhost (porta 80)  | –          | –         |
| wp-admin    | http://localhost/wp-admin/   | rodrigo    | CvQkfMxYOMBj!26 |
| phpMyAdmin  | http://localhost:8081        | root       | antonio2  |

Base de dados: `wordpress`, utilizador `wp_user` / `wp_password` (ver `.env`).

> Nota: estas credenciais são apenas de um ambiente local de testes.

## Como foram gerados `db/backup.sql` e `wp-content/`

```
docker compose exec db sh -c 'mysqldump -uroot -p$MYSQL_ROOT_PASSWORD --single-transaction --set-gtid-purged=OFF --result-file=/tmp/backup.sql wordpress'
docker compose cp db:/tmp/backup.sql ./db/backup.sql
```

A pasta `wp-content/` está montada diretamente no contentor do WordPress
(`./wp-content:/var/www/html/wp-content`), por isso já fica atualizada no disco.
