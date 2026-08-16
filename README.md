# MooseWeb3 Banking App

[English](#english) | [Français](#français) | [Português](#português)

---

## English

A simple front-end banking application built with HTML, CSS, and vanilla JavaScript.

The project simulates a basic bank account with balance management, transaction history, and persistent browser storage. It also includes a command-line version powered by Node.js.

### Live demo

[Open the MooseWeb3 Banking App](https://mooseweb3.github.io/banking/)

### Features

- View the account owner and current balance
- Deposit funds
- Withdraw funds with balance validation
- Track transaction history
- Change the account owner
- Reset the account
- Persist browser data with LocalStorage
- Use a responsive interface on desktop and mobile
- Run an optional command-line version with Node.js

### Technology

- HTML5
- CSS3
- Vanilla JavaScript (ES6)
- Browser LocalStorage API
- Node.js for the command-line version

No frameworks or external libraries are required.

### Run locally

For the web application, open `index.html` in a browser. You can also serve the folder with any local static web server.

For the command-line application, run:

```bash
node index.js
```

Available commands:

```text
deposit 50
withdraw 20
balance
history [number]
setowner NAME
exit
```

### Project structure

```text
banking/
├── index.html   # Web application markup
├── style.css   # Responsive interface styles
├── app.js      # Web application logic and LocalStorage
├── index.js    # Node.js command-line application
└── README.md   # Project documentation
```

### Data storage

The web version stores account data in the browser's LocalStorage. The command-line version creates an `account.json` file after account data changes.

---

## Français

Une application bancaire front-end simple, développée avec HTML, CSS et JavaScript pur.

Ce projet simule un compte bancaire de base avec gestion du solde, historique des transactions et stockage persistant dans le navigateur. Il comprend également une version en ligne de commande fonctionnant avec Node.js.

### Démonstration en ligne

[Ouvrir l'application bancaire MooseWeb3](https://mooseweb3.github.io/banking/)

### Fonctionnalités

- Afficher le titulaire du compte et le solde actuel
- Déposer des fonds
- Retirer des fonds avec validation du solde
- Consulter l'historique des transactions
- Modifier le titulaire du compte
- Réinitialiser le compte
- Conserver les données dans le navigateur avec LocalStorage
- Utiliser une interface adaptée aux ordinateurs et aux appareils mobiles
- Exécuter une version facultative en ligne de commande avec Node.js

### Technologies

- HTML5
- CSS3
- JavaScript pur (ES6)
- API LocalStorage du navigateur
- Node.js pour la version en ligne de commande

Aucun framework ni aucune bibliothèque externe ne sont nécessaires.

### Exécution locale

Pour l'application web, ouvrez `index.html` dans un navigateur. Vous pouvez aussi servir le dossier avec n'importe quel serveur web statique local.

Pour l'application en ligne de commande, exécutez :

```bash
node index.js
```

Commandes disponibles :

```text
deposit 50
withdraw 20
balance
history [nombre]
setowner NOM
exit
```

### Structure du projet

```text
banking/
├── index.html   # Structure de l'application web
├── style.css   # Styles de l'interface adaptative
├── app.js      # Logique web et LocalStorage
├── index.js    # Application Node.js en ligne de commande
└── README.md   # Documentation du projet
```

### Stockage des données

La version web conserve les données du compte dans le LocalStorage du navigateur. La version en ligne de commande crée un fichier `account.json` après une modification des données du compte.

---

## Português

Um aplicativo bancário front-end simples, desenvolvido com HTML, CSS e JavaScript puro.

O projeto simula uma conta bancária básica com gerenciamento de saldo, histórico de transações e armazenamento persistente no navegador. Ele também inclui uma versão de linha de comando executada com Node.js.

### Demonstração online

[Abrir o aplicativo bancário MooseWeb3](https://mooseweb3.github.io/banking/)

### Recursos

- Visualizar o titular da conta e o saldo atual
- Depositar valores
- Sacar valores com validação do saldo
- Acompanhar o histórico de transações
- Alterar o titular da conta
- Redefinir a conta
- Manter os dados no navegador com LocalStorage
- Usar uma interface responsiva em computadores e dispositivos móveis
- Executar uma versão opcional de linha de comando com Node.js

### Tecnologias

- HTML5
- CSS3
- JavaScript puro (ES6)
- API LocalStorage do navegador
- Node.js para a versão de linha de comando

Nenhum framework ou biblioteca externa é necessário.

### Execução local

Para o aplicativo web, abra `index.html` em um navegador. Você também pode servir a pasta usando qualquer servidor web estático local.

Para o aplicativo de linha de comando, execute:

```bash
node index.js
```

Comandos disponíveis:

```text
deposit 50
withdraw 20
balance
history [número]
setowner NOME
exit
```

### Estrutura do projeto

```text
banking/
├── index.html   # Estrutura do aplicativo web
├── style.css   # Estilos da interface responsiva
├── app.js      # Lógica web e LocalStorage
├── index.js    # Aplicativo Node.js de linha de comando
└── README.md   # Documentação do projeto
```

### Armazenamento de dados

A versão web armazena os dados da conta no LocalStorage do navegador. A versão de linha de comando cria um arquivo `account.json` depois que os dados da conta são alterados.
