# [Aplicacao P. Web2]-loadbalancer

Este projeto é uma atividade da disciplina de GCSI, no qual o objetivo é praticar balanceamento de carga com Nginx por meio de 5 nós e a utilização do algoritmo Round Robin.

## Pré-requisitos para executar o projeto

O projeto utilizado para esta atividade foi o [GranjaWeb](https://github.com/RhuanFelix/GranjaWeb), feito na disciplina de Programação para Web I.

Faça o git clone:

```bash
git clone https://github.com/RhuanFelix/GranjaWeb
```

Entre no projeto e execute os seguintes comandos:

```bash
cd GranjaWeb
npm install
npm run build
```

Após o build, será gerado a pasta `dist` que conterá o projeto compilado. Adicione essa pasta neste projeto.

## Criando os contêineres docker

Para que os contêineres consigam se comunicar, é necessário criar uma rede bridge. Execute o seguinte comando:

```bash
docker network create rede-loadbalancer
```

Agora é necessário criar os 5 nós, utilizando o seguinte comando:

```bash
docker run -d \
  --name node1 \
  --network rede-loadbalancer \
  -v "$(pwd)/dist:/usr/share/nginx/html:ro" \
  nginx:alpine
```

Repita o comando acima para os demais nós, alterando somente o nome do container para node2, node3, node4 e node5.

Após isso criamos outro container que vai ser o responsável por fazer o balanceamento, expondo sua porta para a porta 80 do host, ou em outra porta disponível no seu host:

```bash
docker run -d \
  --name loadbalancer \
  --network rede-loadbalancer \
  -p 80:80 \
  -v "$(pwd)/nginx.conf:/etc/nginx/nginx.conf:ro" \
  -v "$(pwd)/default.conf:/etc/nginx/conf.d/default.conf:ro" \
  nginx:alpine
```

## Arquivos de configuração

Para que o Load Balancer funcione corretamente, foram criados dois arquivos de configuração que são montados dentro do contêiner do Nginx.

### `nginx.conf` (Configuração Global)
Este é o arquivo de configuração principal do Nginx. Ele define como o servidor se comporta no nível do sistema. A seguir, uma explicação do que foi utilizado:

*   **`user nginx;`**: Define que os processos do Nginx rodarão sob o usuário `nginx` por questões de segurança.
*   **`worker_processes auto;`**: Diz ao Nginx para criar automaticamente um processo de trabalho (worker) para cada núcleo de CPU disponível na máquina, otimizando a performance.
*   **`events { worker_connections 1024; }`**: Define o limite máximo de conexões simultâneas que cada worker pode lidar.
*   **`http { ... }`**: Bloco que agrupa todas as configurações relacionadas ao tráfego HTTP.
*   **`log_format main ...`**: Cria um formato personalizado de log. Incluímos a variável `$http_x_forwarded_for` aqui, o que nos permite visualizar no log o IP real do cliente que fez a requisição (mesmo passando pelo Load Balancer).
*   **`include /etc/nginx/conf.d/default.conf;`**: Faz o Nginx incluir as configurações específicas do nosso servidor virtual, que estão no outro arquivo (separação de responsabilidades).

### `default.conf` (Configuração do Load Balancer)
Este arquivo contém as regras de balanceamento e do servidor propriamente dito.

#### O bloco `upstream`
```nginx
upstream nodes {
    zone nodes 64k;
    server node1:80;
    server node2:80;
    server node3:80;
    server node4:80;
    server node5:80;
}
```
*   **`upstream nodes`**: Define um grupo de servidores de backend (os 5 nós).
*   **`zone nodes 64k;`**: Cria uma zona de memória compartilhada entre todos os workers do Nginx. Sem isso, cada worker faria seu próprio Round Robin isolado, o que poderia enviar várias requisições seguidas para o mesmo nó.
*   **`server nodeX:80;`**: Lista os 5 nós. O algoritmo padrão do Nginx é o **Round Robin**, que distribui as requisições sequencialmente e igualmente entre os servidores listados.

#### O bloco `server`
```nginx
server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://nodes;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
*   **`listen 80;`**: O Load Balancer escuta na porta 80.
*   **`location / { ... }`**: Diz que todas as requisições (na raiz `/`) serão tratadas por este bloco.
*   **`proxy_pass http://nodes;`**: Em vez de devolver um arquivo estático, o Nginx repassa (faz proxy reverso) a requisição para o grupo `nodes` definido no `upstream`.
*   **`proxy_set_header X-Real-IP $remote_addr;`**: Envia o IP real do cliente para o nó de destino.
*   **`proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`**: Adiciona o IP do cliente a uma lista de IPs pelos quais a requisição passou. É este cabeçalho que permite aos nós (node1 a node5) saberem a origem real da requisição.
*   **`proxy_set_header Host $host;` e `X-Forwarded-Proto`**: Garantem que o nó de backend saiba qual domínio o cliente digitou e se o acesso foi via HTTP ou HTTPS.