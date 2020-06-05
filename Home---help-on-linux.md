1° Passo Subir o Serviço Postgrees via Docker

→ Remover algum conteiner existente
sudo docker ps -aq
sudo docker rm –force + ID

→ criar conteiner e pgadmin
sudo docker run --name bd-postgres --network=postgres-network -e "POSTGRES_PASSWORD=12345" -p 5432:5432 -v /home/andre/Documentos/PostgreSQL:/var/lib/postgresql/data -d postgres

sudo docker run --name bd-pgadmin --network=postgres-network -p 15432:80 -e "PGADMIN_DEFAULT_EMAIL=teste@teste" -e "PGADMIN_DEFAULT_PASSWORD=12345" -d dpage/pgadmin4

Ok – sucesso pelo postbird (linux) – qualquer gerenciador postgres bd serve

Na nuvem

postgres://arivaqxt:5D_VaKVptmJwojKem6Slo96BILm3jBKl@ruby.db.elephantsql.com:5432/arivaqxt

Testes usando o Insominia – similar ao postman da google
rodar o servidor de backend com nodemon server ou start

Até aqui ok – sucesso

2° Fronte

→ Não há pre requisitos, só abrir o VS e dar ng start

Front em localhost, então porta padrão localhost:4200

– Abriu, contém pequenos Bugs Mais o essencial do crud está funcionando.
