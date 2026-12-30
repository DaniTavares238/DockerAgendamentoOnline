# DockerAgendamentoOnline

Docker único para todos os projetos: PHP 8.3, MySQL 8 e Caddy. Cada projeto é uma pasta aqui dentro, com o próprio repositório.

```
docker-compose.yml
.env                  senhas e portas (não vai para o Git)
caddy/sites/          um arquivo por projeto
php/                  imagem do PHP
agenda-online/        repositório AgendamentoOnline
```

## Primeira vez

```
git clone https://github.com/DaniTavares238/DockerAgendamentoOnline.git
cd DockerAgendamentoOnline
git clone https://github.com/DaniTavares238/AgendamentoOnline.git agenda-online
copy .env.example .env
docker compose up -d --build
```

No Linux, use `cp` no lugar de `copy`. Troque as senhas do `.env` antes de subir.

Abra http://localhost:84/unhas/painel. Os logins de exemplo estão no README do projeto.

## Dia a dia

| Para | Comando |
|---|---|
| Subir | `docker compose up -d` |
| Parar | `docker compose down` |
| Ver os logs | `docker compose logs -f php caddy` |
| Recriar o banco | `docker compose down -v` e depois `docker compose up -d` |

**`down -v` apaga todos os dados de todos os projetos.** Use só no ambiente local.

O `schema.sql` só é lido quando o banco é criado. Depois de mudar o schema, recrie o banco local. Em produção, a mudança precisa ser aplicada com `ALTER TABLE`.

MySQL no computador: `127.0.0.1:3310`, com o usuário e a senha do `.env`.

## Adicionar um projeto

1. Clone o repositório dele aqui e ponha a pasta no `.gitignore`.
2. Monte a pasta nos volumes de `php` e `caddy`, no `docker-compose.yml`.
3. Crie `caddy/sites/<projeto>.caddy`.
4. Ponha as variáveis dele no `.env`, no `.env.example` e no serviço `php`.
5. Crie um banco próprio no mesmo MySQL.

## Antes de ir para a VPS

- `AGENDA_AMBIENTE=producao` e senhas novas no `.env`.
- Remover do `docker-compose.yml` a linha do `seed_exemplo.sql`.
- Configurar domínio e HTTPS no Caddy (abrir as portas 80 e 443).
- Backup diário do banco e do volume `agenda_uploads`, com teste de restauração.
