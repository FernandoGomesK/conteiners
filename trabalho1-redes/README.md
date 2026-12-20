# Trabalho 1: Containers e comunicação em redes Docker

Disciplina: Virtualização, Containers e Versionamento de Código (TADS 5)
Integrantes: Fernando Gomes dos Santos, Pedro Henrique Amorim Borges

## Objetivo

Criar quatro containers em duas redes Docker do tipo bridge, demonstrar que
redes distintas são isoladas e que a comunicação entre elas só acontece por
meio de um container conectado às duas redes.

## Arquitetura

```
 rede_front                         rede_back
┌──────────────────────┐          ┌──────────────────────┐
│ container_a          │          │                      │
│ container_d          │          │ container_c          │
│          container_b ─┼──────────┼─ container_b         │
└──────────────────────┘          └──────────────────────┘
```

| Container | Redes | Função |
|---|---|---|
| container_a | rede_front | Cliente de teste |
| container_b | rede_front e rede_back | Intermediário: repassa as conexões (socat) |
| container_c | rede_back | Servidor web (httpd do BusyBox) |
| container_d | rede_front | Segundo cliente de teste |

## Imagem-base

Todos os containers usam `alpine:latest` (ver `Dockerfile`), com os pacotes:
`curl` (requisições HTTP), `iputils` (ping), `socat` (repasse de conexões TCP)
e `busybox-extras` (traz o `httpd`, o servidor web usado no container_c).
O Alpine foi escolhido por ser oficial e muito pequeno.
O `CMD sleep infinity` mantém o container ativo para podermos entrar nele e testar.

## Como iniciar

Dentro da pasta `trabalho1-redes`:

```bash
docker compose up -d --build
docker compose ps
```

Os quatro containers devem aparecer com status `Up`.

## Como testar

| # | Comando | Resultado esperado |
|---|---|---|
| 1 | `docker exec container_a ping -c 2 container_b` | Funciona (mesma rede) |
| 2 | `docker exec container_a ping -c 2 container_d` | Funciona (mesma rede) |
| 3 | `docker exec container_b ping -c 2 container_c` | Funciona (mesma rede, rede_back) |
| 4 | `docker exec container_a ping -c 2 container_c` | Falha: `Name does not resolve` (redes distintas) |
| 5 | `docker exec container_a ping -c 2 -W 2 <IP do container_c>` | Falha por timeout |
| 6 | `docker exec container_a curl -s http://container_b` | Retorna `Resposta do container_c` |

Para o teste 5, obtenha o IP com:
```bash
docker inspect -f "{{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}" container_c
```

## Como funciona a comunicação intermediada

O `container_a` não alcança o `container_c`, porque as redes são isoladas
(o Docker não roteia automaticamente entre redes bridge). Só o `container_b`
está nas duas redes. Nele, o `socat` escuta a porta 80 na `rede_front` e, a
cada conexão, abre outra com o `container_c` pela `rede_back`, copiando os
dados nos dois sentidos. Quem faz a ponte é esse componente, não o Docker.

## Comandos utilizados

| Comando | Finalidade |
|---|---|
| `docker compose up -d --build` | Constrói a imagem e cria redes e containers |
| `docker compose ps` | Lista os containers do projeto e seus estados |
| `docker network ls` | Lista as redes existentes |
| `docker network inspect trabalho1-redes_rede_front` | Mostra IPs e containers da rede_front |
| `docker network inspect trabalho1-redes_rede_back` | Mostra IPs e containers da rede_back |
| `docker inspect container_b` | Mostra as configurações do container, incluindo as duas redes |
| `docker exec <container> <comando>` | Executa um comando dentro do container |
| `ping` | Testa a conectividade e a resolução de nomes |
| `curl` | Faz a requisição HTTP |
| `docker compose logs <container>` | Mostra os logs (diagnóstico) |
| `docker compose down` | Para e remove containers e redes |

## Adaptações e limitações

- Usamos o Docker Compose para criar as redes e os containers (o enunciado
  permite, embora recomende a configuração manual).
- O repasse feito pelo `socat` é em nível TCP (não interpreta HTTP). É
  suficiente para a demonstração; em um cenário real, um proxy como o Nginx
  seria mais adequado.
- O `httpd` não está no BusyBox padrão do Alpine; foi necessário instalar o
  pacote `busybox-extras`.