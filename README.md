[README.md](https://github.com/user-attachments/files/26951908/README.md)
# cypress-testsRE
README + login.cy.js + carrinho.cy.js + config prontos para rodar
# 🤖 Cypress Tests — Vitor Rosa

> Testes automatizados E2E com Cypress no site SauceDemo.

---

## 📋 Sobre este repositório

Testes End-to-End automatizados com **Cypress** usando o site [SauceDemo](https://www.saucedemo.com) — uma aplicação criada especificamente para prática de QA. Os testes cobrem os principais fluxos da aplicação.

---

## 🛠️ Tecnologias

![Cypress](https://img.shields.io/badge/Cypress-17202C?style=for-the-badge&logo=cypress&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

---

## 📁 Estrutura

```
cypress-tests/
├── cypress/
│   └── e2e/
│       ├── login.cy.js
│       ├── carrinho.cy.js
│       └── checkout.cy.js
├── cypress.config.js
├── package.json
└── README.md
```

---

## 🧪 Cenários Automatizados

### Login (`login.cy.js`)

| # | Cenário | Tipo |
|---|---|---|
| 01 | Login com usuário válido | ✅ Positivo |
| 02 | Login com usuário bloqueado | ❌ Negativo |
| 03 | Login com senha incorreta | ❌ Negativo |
| 04 | Login com campos vazios | ❌ Negativo |

### Carrinho (`carrinho.cy.js`)

| # | Cenário | Tipo |
|---|---|---|
| 01 | Adicionar produto ao carrinho | ✅ Positivo |
| 02 | Remover produto do carrinho | ✅ Positivo |
| 03 | Verificar contador do carrinho | ✅ Positivo |

### Checkout (`checkout.cy.js`)

| # | Cenário | Tipo |
|---|---|---|
| 01 | Finalizar compra com dados válidos | ✅ Positivo |
| 02 | Tentar finalizar sem preencher dados | ❌ Negativo |
| 03 | Verificar valor total do pedido | ✅ Positivo |

---

## ▶️ Como Executar

### Pré-requisitos
- Node.js instalado
- npm instalado

### Instalação

```bash
# Clonar o repositório
git clone https://github.com/vithorrosa/cypress-tests

# Entrar na pasta
cd cypress-tests

# Instalar dependências
npm install
```

### Executar os testes

```bash
# Modo visual (recomendado para visualizar os testes)
npx cypress open

# Modo headless (terminal)
npx cypress run
```

---

## 🌐 Site Testado

**SauceDemo** — https://www.saucedemo.com

Credenciais de teste:
- Usuário: `standard_user`
- Senha: `secret_sauce`

---

## 👨‍💻 Autor

**Vithor Rosa** — QA Engineer
- LinkedIn: [vitor-rosa](https://www.linkedin.com/in/vitor-rosa-2886883b8/)
- Email: vithorrosa@outlook.com
