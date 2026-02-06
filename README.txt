📘 Projeto: Mensagem de Boas-Vindas com JavaScript
📋 Descrição

Este é um projeto simples feito com HTML + JavaScript que interage com o usuário pedindo seu nome e exibindo uma saudação personalizada na tela.

Quando a página é aberta:

Um prompt solicita o nome do usuário

O usuário digita o nome

A página mostra uma mensagem de boas-vindas automaticamente

🚀 Tecnologias utilizadas

HTML5

JavaScript (Vanilla JS)

📂 Estrutura do projeto
/projeto
 ├─ index.html
 └─ README.md

▶️ Como executar

Abra o arquivo .html no navegador

Digite seu nome na caixa que aparecer

Veja a mensagem personalizada exibida na página

💻 Como funciona
Código principal:
var js_nome;
js_nome = window.prompt('Entre com seu nome: ', 'Digite seu nome nesta caixa');
document.write('Olá ' + js_nome + ' Seja Bem-Vindo!');

Explicação:

prompt() → recebe o nome do usuário

variável js_nome → armazena o valor digitado

+ → concatena textos

document.write() → exibe a mensagem na página

🧠 Exemplo de uso
Entrada:
Lucas

Saída:
Olá Lucas Seja Bem-Vindo!

🔧 Possíveis melhorias

Você pode evoluir o projeto adicionando:

Campo input ao invés de prompt

Botão "Enviar"

Exibir mensagem em uma <div>

Adicionar CSS para estilização

Usar alert() ou innerHTML

Validar se o nome foi digitado

📚 Objetivo educacional

Ideal para iniciantes aprenderem:

Variáveis

Entrada de dados com prompt

Manipulação de strings

Saída com document.write

Interação básica com usuário