## Rodando com Docker

**Construir a imagem:**

```bash
docker build -t opstrack-api:0.1.0 .
```

**Rodar o container (em segundo plano):**

```bash
docker run -d --name opstrack -p 8000:8000 opstrack-api:0.1.0
```

**Porta:** a API responde na porta 8000. Teste com:

```bash
curl localhost:8000/status
```

**Parar e remover o container:**

```bash
docker stop opstrack
docker rm opstrack
```

Se a porta 8000 estiver ocupada, use `-p 8001:8000` e acesse a porta 8001.