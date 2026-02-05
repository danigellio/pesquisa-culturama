# Culturama – Formulário de Pesquisa Online

Este projeto é um **formulário de pesquisa online** desenvolvido em HTML e CSS, com foco em **semântica, acessibilidade, validação de dados e boa experiência do usuário**.  
Ele simula um formulário real de coleta de informações para a plataforma **Culturama**.

---

## 📋 Funcionalidades

- Coleta de **dados pessoais**
- Seleção de **perfil do usuário**
- Registro de **hábitos e preferências**
- Avaliação da **qualidade do serviço**
- Validação de campos obrigatórios
- Feedback visual para campos válidos e inválidos
- Envio de dados via método `GET`

---

## 🧱 Estrutura do Formulário

O formulário está organizado em `fieldset`, facilitando a leitura e a usabilidade:

### 🔹 Dados Pessoais
- Nome e sobrenome
- Idade (com limite mínimo e máximo)
- Data de nascimento
- Email
- Telefone com validação por padrão (`pattern`)
- Upload de imagem

### 🔹 Perfil
- Gênero (radio buttons)
- Estado civil
- Estado e cidade

### 🔹 Hábitos
- Redes sociais (checkbox)
- Estilo musical (com `datalist`)
- Cor favorita

### 🔹 Opinião
- Avaliação do serviço
- Campo de texto livre para comentários

### 🔹 Confirmações
- Aceite obrigatório para participação na pesquisa
- Opção para receber o resultado por email

---

## ♿ Acessibilidade

O projeto segue boas práticas de acessibilidade:

- Uso correto de `label` associado a `input`
- `aria-describedby` para textos de ajuda
- `aria-label` nos botões
- Estrutura semântica com `<main>`, `<header>`, `<section>` e `<form>`

---

## 🎨 Estilização (CSS)

- Reset básico com `box-sizing: border-box`
- Layout centralizado com `max-width`
- Tipografia com **Google Fonts**
- Feedback visual:
  - Campos válidos → borda verde
  - Campos inválidos → borda vermelha
- Botões com efeito `hover`
- Formulário com visual limpo e responsivo

---

## 🛠 Tecnologias Utilizadas

- **HTML5**
- **CSS3**
- **Google Fonts**
- Validações nativas do HTML

---
