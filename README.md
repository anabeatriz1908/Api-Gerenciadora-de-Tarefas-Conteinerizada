# 📌 Tasks API

Este projeto é uma API desenvolvida em **Python (Flask)** para gerenciamento de tarefas.  
Ela pode ser executada diretamente no ambiente local ou dentro de um container Docker.  

---

## ⚙️ Pré-requisitos

Antes de rodar o projeto, você precisa ter instalado em sua máquina:

- [Python 3.11+](https://www.python.org/downloads/)
- [Docker](https://www.docker.com/)

---

## ▶️ Rodando a API Localmente

Clone o repositório e instale as dependências necessárias:

```bash
pip install -r requirements.txt

Depois, execute o servidor:
```bash
python app.py

A API estará disponível em:
http://127.0.0.1:5002

# 🐳 Rodando a API com Docker 
1. Construir a imagem
bash
Copiar código
docker build -t tasks-api .
2. Executar o container
bash
Copiar código
docker run -d -p 5002:5002 tasks-api
A API estará disponível em:
👉 http://127.0.0.1:5002

📖 Documentação
A documentação da API está disponível via Swagger no endpoint:

👉 http://127.0.0.1:5002/apidocs/

📂 Estrutura do Projeto
csharp
Copiar código
.
├── app.py                # Arquivo principal da aplicação
├── requirements.txt      # Dependências do projeto
├── Dockerfile            # Configuração do container Docker
├── static/               # Arquivos estáticos (CSS, JS, etc.)
├── templates/            # Templates HTML (se aplicável)
└── ...

👩‍💻 Autores
Ana Beatriz Silva Santos
Luiz Otávio Santos Silva
Murillo Rodrigues Santos Pereira
Uatila dos Santos Silva
