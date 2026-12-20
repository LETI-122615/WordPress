# WordPress — CV de Rodrigo Chaves

Projeto individual da **Ficha 6 de Engenharia de Software** (Iscte, 2026/2027), alínea C: aplicação multi-contentor (WordPress + MySQL + phpMyAdmin) orquestrada com **Docker Compose**, com um site WordPress que apresenta o meu CV.

## Estrutura

```
WordPress/
|-- docker-compose.yml   <- define os 3 contentores e a rede interna "back"
|-- .env.example         <- variáveis usadas pelo docker-compose.yml
|-- db/
|   `-- backup.sql       <- mysqldump da base de dados "wordpress"
|-- wp-content/          <- temas, plugins e uploads do WordPress
`-- README.md
```

## Como executar

1. Copiar `.env.example` para `.env` (ou criar o `.env` com os mesmos valores).
2. Na pasta do projeto, executar:
   ```
   docker compose up -d
   ```
   Na primeira execução, o MySQL importa automaticamente o `db/backup.sql`.
3. Aceder aos serviços:

| Serviço | URL | Credenciais |
|---|---|---|
| WordPress (site do CV) | http://localhost (porta **80**) | — |
| Consola de administração | http://localhost/wp-admin/ | utilizador **admin** · password **CvGhcyTSDrhd#26** |
| phpMyAdmin | http://localhost:8081 | utilizador **root** · password **antonio2** |

## Detalhes da configuração

- **Porta do WordPress:** 80
- **Porta do phpMyAdmin:** 8081
- **Base de dados:** `wordpress` (MySQL, sem porta exposta ao host; acessível apenas pela rede interna `back`)
- **Idioma do WordPress:** Português (Portugal)

## Comandos usados para gerar os artefactos

Dump da base de dados:
```
docker exec <ID_contentor_MySQL> mysqldump -uroot -p<MYSQL_ROOT_PASSWORD> --single-transaction --set-gtid-purged=OFF wordpress > db/backup.sql
```

Cópia da pasta wp-content:
```
docker cp <ID_contentor_wordpress>:/var/www/html/wp-content ./wp-content
```
