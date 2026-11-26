# Registros de Uso de IA

## 📖 Sobre o Projeto

Este projeto foi desenvolvido durante as aulas do curso de Desenvolvimento de Sistemas do SENAI, com o objetivo de registrar e acompanhar o uso da Inteligência Artificial em empresas, escolas e outros setores.

O sistema permite cadastrar usuários e registrar informações sobre o uso de IA, como finalidades, tecnologias utilizadas, revisões humanas e níveis de risco.

## 📊 Diagramas

Os diagramas representam a estrutura do banco de dados e o relacionamento entre as tabelas `usuario` e `Uso Ia`.

**Diagrama DER:**
`imagens/Diagrama/mer_der_uso_ia.png`

![Diagrama DER](./imagens/Diagrama/mer_der_uso_ia.png)

**Diagrama MER:**
`imagens/Diagrama/mer_der_logico.png`

![Diagrama MER](./imagens/Diagrama/mer_der_logico.png)

## 🛠️ Tecnologias Utilizadas

- Node.js
- Express
- MariaDB / MySQL
- CORS
- Thunder Client / Postman / Insomnia

## 🚀 Como Executar o Projeto

### 1. Pré-requisitos

- Node.js instalado.
- XAMPP instalado.
- MySQL iniciado no painel do XAMPP.

### 2. Configurar o Banco de Dados

Execute o script SQL localizado em:

`db/sript.sql`

### 3. Instalar as Dependências

No terminal, dentro da pasta do projeto, execute:

```bash
npm install
```

### 4. Iniciar o Servidor

Execute:

```bash
npm run dev
```

O servidor estará disponível em:

`http://localhost:3000`

## 🧪 Prints dos Testes (Thunder Client)

**1. Teste da Rota Inicial**

Arquivo: `imagens/Prints/teste_inicial.png`

![Testar Rotas](./imagens/Prints/teste_inicial.png)

**2. Cadastrar Usuário**

Arquivo: `imagens/Prints/cadastrar.png`

![Cadastrar Usuário](./imagens/Prints/cadastrar.png)

**3. Listar Usuários**

Arquivo: `imagens/Prints/listar.png`

![Listar Usuários](./imagens/Prints/listar.png)

**4. Listar Riscos**

Arquivo: `imagens/Prints/riscos.png`

![Atualizar Usuário](./imagens/Prints/riscos.png)

**5. Testar Login**

Arquivo: `imagens/Prints/testar_login.png`

![Testar Login](./imagens/Prints/testar_login.png)

---

Projeto desenvolvido para fins de aprendizado no curso de Desenvolvimento de Sistemas – SENAI.