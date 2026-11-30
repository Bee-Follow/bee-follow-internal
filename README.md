# 🐝 Data Aquino Arduino API

## 📖 Sobre o Projeto

A **Data Aquino Arduino API** é uma API desenvolvida como parte do projeto de pesquisa e inovação Bee Follow, realizado no primeiro semestre do curso de Ciência da Computação.

Sua finalidade é realizar a comunicação entre o Arduino e o banco de dados MySQL, recebendo as informações coletadas pelo sensor de temperatura LM35 e permitindo o armazenamento das medições realizadas nas colmeias.

A API funciona como uma intermediária entre o hardware e o banco de dados, organizando o recebimento e o envio das informações para que possam ser utilizadas posteriormente no dashboard do Bee Follow.

## ✨ Funcionalidades

- **Recebimento de Dados:** Recebe as informações de temperatura enviadas pelo Arduino.
- **Integração com MySQL:** Realiza a comunicação com o banco de dados para armazenar as medições.
- **Registro de Temperatura:** Permite registrar os dados coletados pelo sensor LM35.
- **Disponibilização de Dados:** Possibilita que as informações armazenadas sejam utilizadas por outras partes do sistema.
- **Integração com o Bee Follow:** Atua como uma das etapas responsáveis pelo fluxo de dados do projeto.

## 🛠️ Tecnologias Utilizadas

**Back-end:**
- Node.js
- Express

**Banco de Dados:**
- MySQL
- VMLinux (servidor Linux)

**Hardware:**
- Arduino Uno R3
- Sensor de temperatura LM35

## ⚙️ Funcionamento da API

O fluxo de comunicação acontece da seguinte maneira:

1. O sensor LM35 realiza a leitura da temperatura.
2. O Arduino recebe e organiza os dados coletados.
3. A API recebe as informações enviadas pelo Arduino.
4. A API realiza a comunicação com o banco de dados MySQL.
5. Os registros são armazenados para consulta e visualização no dashboard do Bee Follow.

## 📂 Estrutura do Projeto

A API está organizada para separar as responsabilidades do código, facilitando a manutenção e a integração com o restante do sistema.

- **Routes:** Responsáveis por definir os caminhos de acesso da API.
- **Controllers:** Responsáveis por controlar as requisições e executar as operações.
- **Models:** Responsáveis pela comunicação com o banco de dados.

## 🚀 Como Executar o Projeto

### 1. Clonar o repositório

```bash
git clone LINK_DO_REPOSITORIO
```

### 2. Acessar a pasta do projeto

```bash
cd Data-Aquino-Arduino-API
```

### 3. Instalar as dependências

```bash
npm install
```

### 4. Configurar a conexão com o banco de dados

Configure as informações de acesso ao MySQL conforme as variáveis utilizadas no projeto.

### 5. Iniciar a API

```bash
npm start
```

*O comando de inicialização depende da configuração definida no package.json.*

## 🎯 Objetivo da Integração

A API permite que os dados coletados pelas colmeias sejam armazenados e posteriormente analisados. Dessa forma, contribui para o monitoramento térmico e para a identificação de alterações que possam indicar a necessidade de atenção do apicultor.

---

*Desenvolvido como parte do projeto acadêmico Bee Follow, no curso de Ciência da Computação.*
