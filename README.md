# 🚀 Playwright - Primeiros Passos (Hello World)

Este projeto contém um exemplo inicial de automação de testes utilizando o **Playwright**, com foco em execução simples e visual (modo interativo).

---

## 📦 Pré-requisitos

Antes de começar, você precisa ter instalado:

* Node.js (versão recomendada LTS)
* NPM (geralmente já vem com o Node)

Verifique com:

```bash
node -v
npm -v
```

---

## ⚙️ Instalação do projeto

Clone o repositório ou crie um novo projeto:

```bash
npm init -y
npm init playwright@latest
```

Siga as instruções no terminal para configurar o projeto.

---

## 📁 Estrutura do projeto

```bash
.
├── tests/                # Arquivos de teste
│   └── example.spec.ts
├── playwright.config.ts  # Configurações do Playwright
├── package.json
└── node_modules/
```

---

## 🧪 Primeiro teste (Hello World)

Exemplo de teste simples:

```ts
import { test, expect } from '@playwright/test';

test('teste de login com sucesso', async ({ page }) => {
  await page.goto('https://www.saucedemo.com/v1/index.html');

  await page.locator('[data-test="username"]').fill('standard_user');
  await page.locator('[data-test="password"]').fill('secret_sauce');
  await page.locator('[id="login-button"]').click();

  await expect(page).toHaveTitle(/Swag Labs/);
});
```

---

## ▶️ Como executar os testes

### 🔥 Modo padrão (headless)

```bash
npx playwright test
```

---

### 🖥️ Modo interativo (RECOMENDADO)

```bash
npx playwright test --ui --headed
```

Este é o comando padrão utilizado neste projeto.

#### ✅ O que esse modo oferece:

* Interface gráfica (semelhante ao Cypress)
* Execução visual dos testes no navegador
* Possibilidade de rodar testes individualmente
* Debug facilitado
* Melhor análise de falhas

---

## 🎯 Boas práticas adotadas

* Utilização de arquivos `.spec.ts` para testes
* Separação de responsabilidades (tests, config)
* Uso de seletores estáveis (`data-test`)

---

## 🚀 Próximos passos

* Implementar Page Object Model (POM)
* Criar comandos reutilizáveis
* Adicionar testes mais complexos (login, carrinho, etc.)
* Integração com CI/CD

---

## 📚 Documentação oficial

Para mais detalhes:

https://playwright.dev/docs/intro

---

## 💼 Autor

Projeto desenvolvido para fins de estudo e evolução em automação de testes com Playwright.
