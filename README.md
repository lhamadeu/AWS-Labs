🚀 Arquitetura Web em Camadas na AWS com Reverse Proxy
📌 Visão Geral

Este projeto demonstra a implementação de uma arquitetura web em múltiplas camadas (multi-tier) na AWS, utilizando instâncias públicas e privadas com uma camada de reverse proxy.

A solução simula um ambiente próximo ao de produção, com foco em:

Segurança
Isolamento de rede
Boas práticas de arquitetura em cloud
🏗️ Arquitetura
Internet
   ↓
[ EC2 Pública - Nginx Reverse Proxy ] ----\
                                           → [ EC2 Privada - Web Server ]
[ EC2 Pública - Nginx Reverse Proxy ] ----/
⚙️ Tecnologias e Serviços
☁️ AWS EC2 (Instâncias públicas e privadas)
🌐 Nginx (Reverse Proxy e Web Server)
🔐 Security Groups (Controle de acesso de rede)
🧱 Linux (Amazon Linux)
🔧 SSH (Acesso remoto)
🔐 Arquitetura de Segurança
A instância privada não possui acesso direto à internet
O acesso HTTP à instância privada é permitido apenas:
pelas instâncias públicas
O acesso SSH é controlado via Security Groups
Separação clara entre:
Camada pública (entrada)
Camada privada (aplicação)
🌍 Funcionalidades
Roteamento via reverse proxy com Nginx
Dois pontos de entrada (alta disponibilidade básica)
Site hospedado centralmente na instância privada
Segmentação de rede (melhor segurança)
Estrutura preparada para evolução com Load Balancer
🛠️ Etapas de Configuração (Resumo)
1. Criação das Instâncias EC2
2 instâncias públicas
1 instância privada
2. Instalação do Nginx
sudo yum install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
3. Configuração do Servidor Privado
Subir o site em:
/usr/share/nginx/html/
4. Configuração do Reverse Proxy (Instâncias Públicas)
server {
    listen 80 default_server;
    server_name _;

    location / {
        proxy_pass http://<PRIVATE-IP>;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
🔄 Configuração de Rede
Instâncias Públicas

Permitir:

HTTP (80) → 0.0.0.0/0
SSH (22) → Seu IP
Instância Privada

Permitir:

HTTP (80) → Apenas instâncias públicas
SSH (22) → Instâncias públicas (ou bastion)
🧪 Validação
Teste interno (proxy funcionando)
curl localhost
Teste de comunicação interna
curl http://<PRIVATE-IP>
Teste externo

Acessar via navegador:

http://<IP-PUBLICO>
📁 Estrutura do Projeto
/usr/share/nginx/html/
 ├── index.html
 └── style.css
🚀 Possíveis Evoluções
Uso de Load Balancer (ALB)
Implementação de HTTPS (Certbot)
Monitoramento (Netdata / Prometheus)
Containerização com Docker
CI/CD com GitHub Actions
💡 Aprendizados
Implementação de arquitetura em camadas na AWS
Configuração de reverse proxy com Nginx
Controle de acesso com Security Groups
Comunicação entre instâncias privadas e públicas
Troubleshooting de rede e serviços

Luiz Henrique Amadeu
Electrical Engineer | Cloud & DevOps# AWS-Labs
