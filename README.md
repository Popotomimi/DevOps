# DevOps - Configuração de Ambiente com Docker Compose

Este projeto configura um ambiente multi-container usando Docker Compose, incluindo uma aplicação Node.js e um banco de dados PostgreSQL.

## Estrutura do Projeto

- `app/`: Código da aplicação Node.js
  - `index.js`: Servidor Express simples que conecta ao PostgreSQL
  - `package.json`: Dependências da aplicação
  - `Dockerfile`: Dockerfile multi-estágio para a aplicação
- `docker-compose.yml`: Configuração do Docker Compose
- `README.md`: Esta documentação

## Pré-requisitos

- Docker e Docker Compose instalados
- Uma senha para o banco de dados (variável de ambiente `DB_PASSWORD`)

## Configuração

1. Clone ou baixe este repositório.

2. Navegue para o diretório do projeto:

   ```
   cd c:\Users\Roberto\Desktop\DevOps
   ```

3. Crie um arquivo `.env` na raiz do projeto com as variáveis de ambiente:
   ```
   DB_PASSWORD=sua_senha_segura_aqui
   ```
   **Nota:** Nunca commite este arquivo no controle de versão. Adicione `.env` ao `.gitignore`.

## Executando os Containers

Para iniciar os serviços:

```
docker-compose up --build
```

Para executar em background:

```
docker-compose up -d --build
```

## Testando a Aplicação

- A aplicação estará disponível em: http://localhost:3000
- Ela exibirá a hora atual do banco de dados PostgreSQL.

## Parando os Containers

```
docker-compose down
```

## Volumes e Persistência

Os dados do PostgreSQL são persistidos no volume `db_data`. Para remover os dados:

```
docker-compose down -v
```

## Rede Customizada

Os containers se comunicam através da rede `mynetwork`, isolando o tráfego.

## Segurança

- O banco de dados usa um usuário não-root (`appuser`) com permissões limitadas.
- Variáveis de ambiente são usadas para configurações sensíveis.
- A aplicação roda como usuário não-root no container.

## Desenvolvimento

Para modificar a aplicação, edite os arquivos em `app/` e reconstrua:

```
docker-compose up --build
```

## Troubleshooting

- Verifique se a porta 3000 não está em uso.
- Certifique-se de que o Docker está rodando.
- Para logs: `docker-compose logs`
