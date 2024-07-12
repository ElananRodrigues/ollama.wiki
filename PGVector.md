# Como usar o PostgreSQL para armazenar e consultar incorporações de vetores.

As incorporações vetoriais são representações poderosas de pontos de dados em um espaço de alta dimensão e são amplamente utilizadas no Processamento de Linguagem Natural (PNL) e no Aprendizado de Máquina. Armazenar e consultar com eficiência essas incorporações é crucial para a criação de aplicativos escaláveis e de alto desempenho.

Neste post do blog, vou explicar como usar [pgvector](https://github.com/pgvector/pgvector), uma extensão PostgreSQL, para armazenar e consultar o vetor de incorporação de forma eficiente.

# Pré-requisitos
Aqui estão os itens que você precisa estar um pouco familiarizado antes de continuar com este tutorial:

Conhecimento básico de Python e SQL (especificamente [PostgreSQL](https://www.postgresql.org/)'SQL).
- [Docker](https://docs.docker.com/get-started/) instalado no seu sistema.
- [Docker Compose](https://docs.docker.com/compose/) também instalado no seu sistema.

Primeiro, vou explicar como configurar um banco de dados Postgres com o pgvector extensão usando docker e docker-compose.

# Configurando o Banco de Dados
## Passo 1: Criar um Dockerfile

No diretório do projeto, crie um arquivo chamado Dockerfile e adicione o seguinte conteúdo:

```bash
# Use the official Postgres image as a base image
FROM postgres:latest

# Set environment variables for Postgres
ENV POSTGRES_USER=myuser
ENV POSTGRES_PASSWORD=mypassword
ENV POSTGRES_DB=mydb

# Install the build dependencies
USER root
RUN apt-get update && apt-get install -y \
    build-essential \
    git \
    postgresql-server-dev-all \
    && rm -rf /var/lib/apt/lists/*

# Clone, build, and install the pgvector extension
RUN cd /tmp \
    && git clone --branch v0.5.0 https://github.com/pgvector/pgvector.git \
    && cd pgvector \
    && make \
    && make install
```

## Passo 2: Criar um arquivo docker-compose.yml
No diretório do projeto, crie um arquivo chamado docker-compose.yml e adicione o seguinte conteúdo:
```bash
version: "3"

services:
  postgres:
    build: .
    ports:
      - "5432:5432"
    volumes:
      - ./data:/var/lib/postgresql/data
      - ./init_pgvector.sql:/docker-entrypoint-initdb.d/init_pgvector.sql
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: postgres
```

## Passo 3: Criar Inicialização SQL Script
Em seguida, crie um arquivo chamado init_pgvector.sql e adicione o seguinte:
```bash
-- Install the extension we just compiled

CREATE EXTENSION IF NOT EXISTS vector;

/*
For simplicity, we are directly adding the content into this table as
a column containing text data. It could easily be a foreign key pointing to
another table instead that has the content you want to vectorize for
semantic search, just storing here the vectorized content in our "items" table.

"768" dimensions for our vector embedding is critical - that is the
number of dimensions our open source embeddings model output, for later in the
blog post.
*/

CREATE TABLE items (id bigserial PRIMARY KEY, content TEXT, embedding vector(768));
```

Esse script SQL será usado na próxima seção sobre como criar e executar o container docker.

## Passo 3: Construir e Executar o Docker Container
Navegue até o diretório do projeto no terminal e execute o seguinte comando para criar e executar o contêiner Docker usando o Dockerfile e docker-compose.yml você acabou de criar:

```bash
docker compose up
```