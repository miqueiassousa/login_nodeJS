# login-nodeJs  
API moderna de autenticação construída com **Node.js**, **Express**, **Sequelize** e **MySQL**, seguindo o padrão arquitetural **MVC**.  
O projeto implementa cadastro e login com senhas criptografadas via **bcrypt**, seguindo boas práticas atualizadas (2024–2025).

---

## 1. Padrão Arquitetural Utilizado – MVC

Este projeto segue o padrão **MVC (Model–View–Controller)**.  
Embora APIs REST não utilizem “Views” tradicionais (HTML), o conceito permanece:

- **Model** → representa os dados (tabelas, schemas e regras de domínio).  
- **Controller** → contém a lógica de negócio (processar cadastro, login etc.).  
- **Routes** atuam como a camada responsável pelo "C" do MVC, direcionando requisições para o controller correto.  
- **View** → numa API, é representada pelas respostas JSON enviadas ao cliente.

Portanto, a arquitetura é **totalmente organizada segundo MVC**, mantendo separação clara entre camadas, modularidade e fácil manutenção.

---

## 2. Estrutura Completa do Projeto

```
login-nodeJs/
│
├── config/                             # Configurações da aplicação
│   └── database.js                     # Configuração Sequelize + MySQL
│
├── models/                             # M da arquitetura MVC
│   ├── index.js                        # Autentica e sincroniza Models
│   └── Cliente.js                      # Model do usuário
│
├── controllers/                        # C da arquitetura MVC
│   └── clienteController.js            # Lógica de cadastro e login
│
├── routes/                             # Parte do C (Controlador de rotas)
│   └── clienteRoutes.js                # Rotas relacionadas a usuários
│
├── app.js                              # Servidor, carregamento do MVC e inicialização
└── package.json
```

---

## 3. Objetivo da Arquitetura

- Organizar o código seguindo boas práticas de MVC  
- Separar responsabilidades em camadas claras  
- Simplificar manutenção e escalabilidade  
- Permitir crescimento futuro (JWT, serviços, middlewares, migrations, etc.)  
- Utilizar Sequelize como ORM moderno para abstração do MySQL  

---

## 4. Tecnologias Utilizadas

- Node.js  
- Express  
- Sequelize  
- MySQL  
- Bcrypt  
- Body-Parser  

---

## 5. Instalação

### 5.1 Clonar o repositório
```bash
git clone https://github.com/seuusuario/login-nodeJs.git
```

### 5.2 Instalar dependências
```bash
npm install
```

Ou manualmente:
```bash
npm install express sequelize mysql2 bcrypt body-parser
```

---

## 6. Configuração do Banco de Dados

Crie o banco no MySQL:
```sql
CREATE DATABASE sequelize;
```

O Sequelize criará automaticamente a tabela `clientes`.

---

## 7. Endpoints da API

### 7.1 Cadastro de Usuário

**POST** `/cadastrar`

Campos esperados:
- email  
- senha  

Exemplo:
```bash
curl -X POST http://localhost:3000/cadastrar \
 -d "email=teste@teste.com" \
 -d "senha=123456"
```

---

### 7.2 Login

**POST** `/login`

Exemplo:
```bash
curl -X POST http://localhost:3000/login \
 -d "email=teste@teste.com" \
 -d "senha=123456"
```

---

## 8. Explicação das Pastas

### config/
Contém apenas a configuração do banco de dados com Sequelize.

### models/ (Model)
Define o formato das tabelas e suas validações.

### controllers/ (Controller)
Contém a lógica de negócio:
- cadastrar usuário  
- validar email  
- comparar senha  
- retornar respostas  

### routes/
Direciona requisições (HTTP) para os controllers.

### app.js
Carrega rotas, middlewares, sincroniza models e sobe o servidor.

---

## 9. Por que esta arquitetura é recomendada?

- Usada no mercado atual (2024–2025)  
- Alta separação de responsabilidades  
- Facilita escalabilidade  
- Ideal para APIs REST  
- Compatível com Clean Architecture futuramente  

---

## 10. Próximos Passos Possíveis

- JWT Authentication  
- Refresh Tokens  
- Recuperação de senha  
- Migrations com Sequelize CLI  
- Dockerfile  
- Versionamento de rotas (v1, v2, etc.)  
- Testes automatizados  

---

## 11. Licença

Pode ser adicionada conforme sua necessidade (MIT recomendado).

---

## 12. Considerações Finais

Este projeto implementa login e cadastro utilizando uma arquitetura moderna, organizada e baseada em MVC.  
A estrutura foi planejada para permitir expansão futura sem perder clareza ou comprometer a manutenção.

# login_nodeJS
