# 🌾 AgroSilo – Sistema de Monitoramento de Silos Agrícolas

**AgroSilo** é um sistema inteligente de monitoramento ambiental para silos agrícolas. O projeto permite a coleta, análise e visualização de dados como **temperatura** e **umidade**, em tempo real, através de uma plataforma web acessível, com notificações e visualizações interativas.

---

## 📌 Funcionalidades Principais

- Monitoramento remoto de temperatura e umidade em silos
- Armazenamento em banco de dados na nuvem (MongoDB Atlas)
- Dashboard Web com dados em tempo real
- Sistema de alertas via chatbot (Telegram)
- Suporte a Progressive Web App (PWA)

---

## 🚀 Tecnologias Utilizadas

### 🔧 Backend
- [Node.js](https://nodejs.org/)
- [Express.js](https://expressjs.com/)
- [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- [Telegram Bot API](https://core.telegram.org/bots/api)

### 🎨 Frontend
- HTML5
- CSS3
- JavaScript 
- Progressive Web App (PWA)
- Deploy via [Netlify](https://www.netlify.com/)

---

## 🛠️ Como Utilizar este Projeto

### 1. Clone o Repositório

```bash
git clone https://github.com/seu-usuario/agrosilo.git
cd agrosilo
```

---
## 2. Instale as Dependências

Certifique-se de que você tem o Node.js instalado. Em seguida, instale os pacotes necessários:
```bash
npm install
```

## 3. Configure seu Banco de Dados MongoDB Atlas

Acesse MongoDB Atlas
 e crie um cluster gratuito.

Crie um banco de dados e obtenha sua string de conexão (URI).

No diretório raiz do projeto, crie um arquivo .env com o seguinte conteúdo:
```bash
MONGO_URI=sua_string_de_conexao_do_mongo
```


Exemplo de URI:
```bash

MONGO_URI=mongodb+srv://usuario:senha@cluster0.mongodb.net/agrosilo?retryWrites=true&w=majority
```

## 4. Inicie o Servidor Backend

Com tudo configurado, execute o servidor com o comando:
```bash
node server.js
```



O backend ficará disponível por padrão em http://localhost:3000.

## 5. Acesse o Frontend

 Para visualizá-lo localmente, basta abrir o arquivo index.html no seu navegador.

Ou, se preferir, você pode hospedar a aplicação em serviços como Netlify para acesso via web.



## 👥 Equipe Desenvolvedora

Edson Santana

Nycolle Jenifer

Juliana Reis

Patrícia Betania

Ricardo Lacerda

## 📄 Licença

Este projeto é de uso educacional e está licenciado sob os termos da MIT License.

## 📬 Contato

Para dúvidas, sugestões ou contribuições, entre em contato com a equipe ou abra uma issue neste repositório.

