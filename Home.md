# Tutoriais Java Script
## Acender Lâmpada com JS
### Introdução 
O objetivo desse tutorial é fazer um efeito de acender e apagar lâmpada usando alteração de source pelo Java Script

### 1 Passo : 
Criar um arquivo html com o seguinte código : 
    `<!DOCTYPE html>

    <html lang="pt-br">

    <head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <link rel="stylesheet" href="style.css">

    <title>Acendendo Led</title>

    </head>

    <body>

    <h1>Acendendo uma lampada com JavaSript</h1>

    <h2>O que o JavaScript pode fazer?</h2>

    <p>JavaScript pode mudar um atributo HTML.</p>

    <p>Nesse caso JavaScript muda o valor de src (source) atributo de uma imagem.</p>

    <button onclick="mudaIMG('acesa.png')">Acender</button>

    <img id="myImage" src="apagada.png">

    <button onclick="mudaIMG('apagada.png')">Apagar</button>

    <script src="script.js"></script>

    </body>

    </html>`

* Note que a presença do seguinte link ao Java Script é necessário : 
    `<script src="script.js"></script>`

### 2 Passo : 
Adicionar os arquivos de imagens a pasta dos arquivos no caso estou usando os nomes acesa.png e apagada.png


### 3 Passo : 
Criar o arquivo Java Script com o seguinte código : 
    `function mudaIMG(img){
    document.getElementById('myImage').src=img;
    }`
* Esse código cria uma função que altera a source da imagem sempre que chamada

### 4 Passo : 
Salvar os arquivos e rodar em seu navegador .

Pronto, agora você tem uma lâmpada que apaga e acende feita com Java Script


***

***


## Mostrar data com Java Script
### Introdução
Esse tutorial serve para mostrar como exibir a data em uma página hmtl com Java Script

### 1 Passo : 
Criar um arquivo html com o seguinte código : 
    `<!DOCTYPE html>

    <html lang="en">

    <head>

    <meta charset="UTF-8">

    <meta http-equiv="X-UA-Compatible" content="IE=edge">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Página HMTL JS</title>

    </head>

    <body>

    <h1>Página HMTL JS</h1>

    <button type="button" onclick="dataJS()">exibe data e hora</button>

    <p id="data2"></p>

    <script src="script.js"></script>

   </body>

   </html>`

* Note que a presença do seguinte link ao Java Script é necessário : 
    `<script src="script.js"></script>`

### 2 Passo : 
Criar o arquivo Java Script com o seguinte código : 
    `function dataJS() {
    document.getElementById('data2').innerHTML = Date();
    }`
* Esse código exibe a data e hora local sempre que chamada

### 4 Passo : 
Salvar os arquivos e rodar em seu navegador .

Pronto, agora você tem um relógio feito com Java Script
