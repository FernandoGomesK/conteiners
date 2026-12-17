Trabalho 1: Redes e Comunicação entre Containers

O conceito central aqui é o isolamento de redes Bridge customizadas no Docker. Diferente da rede bridge padrão (onde os containers só se enxergam por IP e não por nome), redes bridge criadas pelo usuário possuem um DNS interno embutido, permitindo que os containers se comuniquem usando o próprio nome do serviço.
1. Estrutura da pasta
Directory tree
Tree
Código
trabalho1-redes/
Copy path
Dockerfile
Copy path
docker-compose.yml
Copy path
2. O Dockerfile (imagem leve com ferramentas de rede)

Usar uma imagem base alpine com curl e iputils (para o ping) garante um build rápido e leve para a demonstração.
Dockerfile

FROM alpine:latest
RUN apk add --no-cache curl iputils
CMD ["sh", "-c", "sleep infinity"]

3. O docker-compose.yml

Vamos criar duas redes isoladas (rede_a e rede_b) e três containers: container_a1 e container_a2 na rede_a, e container_b1 na rede_b.
YAML
Tree
Código
services:
Copy path
container_a1:
Copy path
build: .
Copy path
container_name: container_a1
Copy path
networks:1 item
Copy path
container_a2:
Copy path
build: .
Copy path
container_name: container_a2
Copy path
networks:1 item
Copy path
container_b1:
Copy path
build: .
Copy path
container_name: container_b1
Copy path
networks:1 item
Copy path
networks:
Copy path
rede_a:
Copy path
driver: bridge
Copy path
rede_b:
Copy path
driver: bridge
Copy path
4. Roteiro da Demonstração Prática

Suba o ambiente com docker compose up -d --build e execute os testes no terminal:

    Inspecionar as redes criadas (opcional, mas ótimo para mostrar):
    Bash

    docker network ls
    docker network inspect trabalho1-redes_rede_a

    Comunicação na mesma rede (Sucesso):
    Bash

    docker exec -it container_a1 ping -c 3 container_a2

    O que mostrar: O DNS interno do Docker resolve o nome container_a2 para o IP dele na rede_a e os pacotes retornam normalmente.

    Isolamento entre redes distintas (Falha esperada):
    Bash

    docker exec -it container_a1 ping -c 3 container_b1

    O que mostrar: A resolução de nome falha (bad address 'container_b1'). Mesmo se você pegar o IP exato do container_b1 com docker inspect e tentar pingar pelo IP, a conexão dará timeout porque o Docker bloqueia o tráfego entre bridges diferentes via regras de firewall (iptables).

    Bônus conceitual: Se o professor perguntar "como faria para um container falar com os dois lados sem um Gateway?", basta explicar que um container pode estar conectado a múltiplas redes simultaneamente (ex.: listando rede_a e rede_b na chave networks: dele).

Trabalho 2: Containerização de Aplicação Existente (Mínimo 3 Containers)

Uma forma muito limpa de estruturar esse trabalho é usar uma aplicação que você já tenha pronta — por exemplo, uma API em FastAPI (com controle-estoque-api) ou Spring Boot, acoplada a um PostgreSQL e a um Nginx (ou frontend em React/HTML) como terceiro container.
Arquitetura em 3 Camadas
Plaintext

[ Navegador ] ──(porta 80/8080)──> [ 1. Frontend / Nginx ]
                                           │
                                    (rede interna)
                                           ▼
                                   [ 2. Backend / API ]
                                           │
                                    (rede interna)
                                           ▼
                                   [ 3. Banco de Dados ] (volume persistente)

Estrutura de Pastas Sugerida
Directory tree
Tree
Código
trabalho2-app/
Copy path
docker-compose.yml
Copy path
backend/
Copy path
Dockerfile
Copy path
frontend/ (ou nginx/)
Copy path
Dockerfile
Copy path
nginx.conf
Copy path
Exemplo de docker-compose.yml com Boas Práticas

Esse modelo já aplica segmentação de redes (conectando o Trabalho 1 ao Trabalho 2) e persistência de dados.
YAML
Tree
Código
services:
Copy path
db:
Copy path
image: postgres:16-alpine
Copy path
container_name: app_db
Copy path
environment:3 keys
Copy path
volumes:1 item
Copy path
networks:1 item
Copy path
healthcheck:4 keys
Copy path
backend:5 keys
Copy path
frontend:5 keys
Copy path
volumes:
Copy path
db_data: null
Copy path
networks:
Copy path
rede_frontend:
Copy path
driver: bridge
Copy path
rede_backend:
Copy path
driver: bridge
Copy path
Roteiro para a Explicação Verbal na Apresentação

Para cobrir bem a exigência de explicar como a arquitetura foi dividida e funciona, organize sua fala em 4 pontos rápidos:

    Separação de Responsabilidades: Explique por que você dividiu em 3 containers em vez de rodar tudo junto — cada serviço tem seu próprio ciclo de vida, pode ser atualizado ou reiniciado de forma independente e usa uma imagem otimizada para o seu papel.

    Exposição de Portas (Segurança): Destaque que apenas o container de frontend/proxy expõe a porta 8080 para a máquina hospedeira (ports). O backend e o banco não têm portas expostas para fora.

    Isolamento de Redes: Diga que você criou duas redes bridge (rede_frontend e rede_backend). O frontend não consegue acessar o banco de dados diretamente — apenas o backend participa das duas redes, atuando como a única ponte autorizada.

    Persistência e Ordem de Subida: Mencione o volume nomeado (db_data) para garantir que os dados do banco não se percam ao remover o container (docker compose down), e o depends_on com healthcheck para o backend só iniciar depois que o banco estiver realmente pronto para aceitar conexões.
