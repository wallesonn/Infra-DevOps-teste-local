# Infraestrutura Local com Docker

Esta configuração fornece uma infraestrutura básica local com Portainer, n8n e PostgreSQL usando Docker Compose.

## 🚀 Serviços Incluídos

- **Portainer** (porta 9000/9443): Interface de gerenciamento Docker
- **n8n** (porta 5677): Plataforma de automação de workflows
- **PostgreSQL** (porta 5432): Banco de dados relacional
- **Redis** (porta 6379): Cache e message broker para melhor performance do n8n

## 📋 Pré-requisitos

- Docker instalado
- Docker Compose instalado

## 🔧 Configuração

1. Clone ou navegue até este diretório
2. Revise e ajuste as variáveis de ambiente no arquivo `.env` conforme necessário
3. Inicie os serviços:

```bash
docker-compose up -d
```

## 🌐 Acessando os Serviços

### Portainer
- URL: http://localhost:9000 ou https://localhost:9443
- No primeiro acesso, você precisará criar uma conta de administrador

### n8n
- URL: http://localhost:5677
- Usuário: `walleson` (configurável no .env)
- Senha: `41990099` (configurável no .env)
- Integrado com Redis para melhor performance em filas

### PostgreSQL
- Host: `localhost`
- Porta: `5432`
- Usuário: `walleson` (configurável no .env)
- Senha: `41990099` (configurável no .env)
- Database: `n8n` (configurável no .env)

### Redis
- Host: `localhost`
- Porta: `6379`
- Persistência habilitada (AOF)

## 📝 Comandos Úteis

### Iniciar os serviços
```bash
docker-compose up -d
```

### Parar os serviços
```bash
docker-compose down
```

### Parar e remover volumes (⚠️ apaga os dados)
```bash
docker-compose down -v
```

### Ver logs
```bash
docker-compose logs -f
```

### Ver logs de um serviço específico
```bash
docker-compose logs -f n8n
docker-compose logs -f postgres
docker-compose logs -f redis
docker-compose logs -f portainer
```

### Reiniciar um serviço específico
```bash
docker-compose restart n8n
```

## 🔒 Segurança

⚠️ **IMPORTANTE**: As credenciais padrão são apenas para desenvolvimento local. Altere-as no arquivo `.env` antes de usar em produção.

## 📦 Volumes

Os dados são persistidos nos seguintes volumes Docker:
- `portainer_data`: Dados do Portainer
- `postgres_data`: Dados do PostgreSQL
- `redis_data`: Dados do Redis
- `n8n_data`: Dados e workflows do n8n

## 🌐 Rede

Todos os serviços estão conectados à rede `infra-network`, permitindo comunicação entre eles.

## 🛠️ Personalização

Para personalizar as configurações, edite o arquivo `.env` com suas preferências antes de iniciar os containers.
