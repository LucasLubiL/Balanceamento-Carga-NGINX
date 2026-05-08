# Load Balancer com Docker e Nginx

## 📌 Descrição do Projeto

Este projeto demonstra o conceito de **Alta Disponibilidade (High Availability)** utilizando **Balanceamento de Carga (Load Balancing)** com **Nginx e Docker**.

São utilizados dois servidores web idênticos (web1 e web2), e um terceiro container com Nginx atuando como **proxy reverso**, distribuindo as requisições entre eles.

Também é demonstrada a **tolerância a falhas**, onde o sistema continua funcionando mesmo com a queda de um servidor.

---

## 📁 Estrutura do Projeto

```bash
load-balancer/
│
├── docker-compose.yml
│
├── nginx/
│   └── nginx.conf
│
├── web1/
│   └── index.html
│
├── web2/
│   └── index.html
│
└── README.md
```
---

## ⚙️ Tecnologias Utilizadas

- Docker  
- Docker Compose  
- Nginx  
- HTML básico  

---

## 🧱 Arquitetura

- Web1 → Servidor 1  
- Web2 → Servidor 2  
- Load Balancer → Nginx (proxy reverso)  

---

## 🚀 Como executar o projeto

### 1. Pré-requisitos

- Docker instalado  
- Docker Desktop rodando  

---

### 2. Clonar o repositório

```bash
git clone <https://github.com/LucasLubiL Balanceamento-Carga-NGINX.git>
cd load-balancer
```

---

### 3. Subir o ambiente

Execute na raiz do projeto:

```bash
docker compose up
```

Ou, se necessário:

```bash
docker-compose up
```

---

### 4. Acessar no navegador

Abra:

http://localhost:8080

---

## 🔁 Funcionamento do Load Balancer

Ao acessar o sistema, você verá alternância entre:

- Servidor 1  
- Servidor 2  

Isso acontece porque o Nginx distribui as requisições usando o algoritmo **Round Robin**.

---

## 💥 Teste de Alta Disponibilidade

### 1. Ver containers rodando

```bash
docker ps
```

---

### 2. Derrubar um servidor

```bash
docker stop load-balancer-web1-1
```

---

### 3. Testar no navegador

Atualize:

http://localhost:8080

Agora apenas um servidor continuará respondendo, provando a alta disponibilidade.

---

## 🔄 Reiniciar servidor

```bash
docker start load-balancer-web1-1
```

---

## 🧹 Parar o projeto

```bash
docker compose down
```

---

## 📚 Conceitos aplicados

- Load Balancing  
- Proxy Reverso  
- Alta Disponibilidade  
- Arquitetura Distribuída  
- Containers com Docker  

---

---

## 📚 Link Vídeo

chttps://youtu.be/Le-2zNmGi6A

---

## 👨‍💻 Autor

Projeto acadêmico de Redes e Sistemas Distribuídos.