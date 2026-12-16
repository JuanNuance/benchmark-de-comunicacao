# Benchmark de comunicação: gRPC e REST

Experimento local em Python para estudar streaming de registros sintéticos gerados com Faker. Uma implementação usa gRPC e Protobuf; a outra usa FastAPI e NDJSON. Os clientes contam registros e bytes de aplicação e relatam as taxas de cada execução.

## Estrutura

- `grpc_service/`: servidor, cliente e contrato `faker_service.proto`.
- `rest/`: rotas `GET /stream?d=<segundos>` e `GET /metrics`, mais cliente aiohttp.
- Os runners foram escritos para quatro pares de processos por 20 segundos. Use o modo manual enquanto o runner não limitar o encerramento aos próprios processos.

## REST local

Use Python 3.13 como ponto de partida. Na raiz do repositório:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install faker fastapi uvicorn aiohttp
python rest/rest_server.py 8001
```

Em outro terminal, com o mesmo ambiente virtual ativo:

```bash
python rest/rest_client.py 8001 3
```

O cliente informa registros, bytes e tempo observado. Reinicie o servidor entre rodadas: `/metrics` acumula dados desde o início do processo. Finalize com Ctrl+C. Use um ambiente local isolado, pois o servidor atual escuta em todas as interfaces.

## gRPC local

O servidor não inicia na revisão atual: o módulo é importado como `gr` e a função `serve` o referencia como `grpc`. Depois de alinhar a referência, os comandos para verificar o cenário são:

```bash
python -m pip install 'grpcio>=1.81.1' 'protobuf==6.33.5'
# Terminal 1
python grpc_service/server.py 50051
# Terminal 2, no mesmo ambiente virtual
python grpc_service/client.py 50051 3
```

O serviço atual não usa TLS. Mantenha a execução isolada.

## Como interpretar as métricas

Os clientes contam bytes da aplicação, não bytes na rede. O REST inclui a quebra de linha do NDJSON, enquanto o gRPC usa o tamanho do registro Protobuf serializado. No servidor, o timer REST termina antes da serialização JSON; o gRPC inclui serialização. Esses tempos não são latência ponta a ponta nem diretamente comparáveis.

A [coleta original](https://github.com/JuanNuance/benchmark-de-comunicacao/blob/cb320b2188dab7c108b9b48e9890d370cb0683ba/README.md) está no histórico. Para uma nova comparação, use os mesmos registros, isole cada rodada e separe geração, codificação e transporte.
