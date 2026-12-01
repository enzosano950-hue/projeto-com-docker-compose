# 🛒 CRUD de Produtos com PHP, MySQL e Docker

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white)

Aplicação web simples para **cadastro, listagem, edição e exclusão de produtos** (CRUD), construída com **PHP 8.2 + Apache** e **MySQL 8.0**, totalmente containerizada com **Docker Compose**. Basta um comando para subir todo o ambiente — sem instalar PHP, Apache ou MySQL na máquina.

Projeto desenvolvido para a disciplina/trabalho **CNW**.

---

## ✨ Funcionalidades

- ➕ **Cadastrar** produtos (nome e preço)
- 📋 **Listar** todos os produtos, do mais recente para o mais antigo
- ✏️ **Editar** um produto existente (o formulário é reaproveitado no modo edição)
- 🗑️ **Excluir** produtos, com confirmação antes de remover
- 💰 Preços exibidos no formato brasileiro (`R$ 1.234,56`)
- 🧱 **Criação automática da tabela** `produtos` na primeira execução — não é necessário rodar nenhum script SQL

## 🧰 Tecnologias

| Camada | Tecnologia |
|---|---|
| Linguagem / Back-end | PHP 8.2 |
| Servidor web | Apache (imagem `php:8.2-apache`) |
| Banco de dados | MySQL 8.0 |
| Acesso a dados | PDO (com *prepared statements*) |
| Front-end | HTML5 e CSS3 |
| Infraestrutura | Docker e Docker Compose |

## 📁 Estrutura do projeto

```
trabalho_CNW/
├── docker-compose.yml   # Orquestra os serviços web (PHP/Apache) e db (MySQL)
├── Dockerfile           # Imagem PHP 8.2 + Apache com extensões pdo, pdo_mysql e mysqli
└── html/
    └── index.php        # Aplicação completa: lógica do CRUD + interface
```

## 🚀 Como executar

### Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) (já incluso no Docker Desktop)

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/<seu-usuario>/<nome-do-repositorio>.git
cd <nome-do-repositorio>

# 2. Suba os containers
docker compose up -d --build

# 3. Acesse no navegador
# http://localhost:9090
```

> ⏳ Na primeira execução, o MySQL pode levar alguns segundos para inicializar. Se aparecer *"Erro de conexão com o banco"*, aguarde um instante e recarregue a página.

Para parar a aplicação:

```bash
docker compose down        # para os containers
docker compose down -v     # para e remove também os dados do banco
```

## 🔌 Serviços e portas

| Serviço | Container | Porta local | Descrição |
|---|---|---|---|
| `web` | `php_apache_app` | **9090** | Aplicação PHP (http://localhost:9090) |
| `db` | `mysql_db` | **3306** | Banco MySQL 8.0 |

O diretório `./html` é montado como volume em `/var/www/html`, então **alterações no código são refletidas imediatamente**, sem precisar reconstruir a imagem.

## 🗄️ Modelo de dados

Tabela `produtos`, criada automaticamente:

| Coluna | Tipo | Observações |
|---|---|---|
| `id` | `INT` | Chave primária, auto incremento |
| `nome` | `VARCHAR(100)` | Obrigatório |
| `preco` | `DECIMAL(10,2)` | Obrigatório |

## 🔒 Boas práticas aplicadas

- **Prepared statements (PDO)** em todas as consultas, protegendo contra SQL Injection
- **`htmlspecialchars()`** na saída dos dados, prevenindo XSS
- Padrão **Post/Redirect/Get**, evitando reenvio de formulário ao atualizar a página

## ⚠️ Aviso

Este projeto tem fins **didáticos**. As credenciais do banco (`root` / `senha_root`) estão definidas diretamente no código e no `docker-compose.yml` e a porta 3306 está exposta. **Não utilize essa configuração em produção.** Para uso real, prefira variáveis de ambiente (arquivo `.env`), um usuário de banco com permissões restritas e proteção CSRF nas ações de exclusão.

## 💡 Possíveis melhorias

- [ ] Mover credenciais para variáveis de ambiente (`.env`)
- [ ] Excluir via `POST` com token CSRF (hoje usa `GET`)
- [ ] Validação de dados no servidor
- [ ] Separar lógica, camada de dados e visão (MVC)
- [ ] Paginação e busca na listagem

## 📄 Licença

Distribuído sob a licença MIT. Veja o arquivo `LICENSE` para mais informações.

---

Feito com ☕ e PHP por **<seu-nome>**.
