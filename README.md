# README - Lista de Alunos em JavaScript

## 📚 Descrição

Este projeto em JavaScript cria uma lista de alunos utilizando um array de objetos.
Cada aluno possui:

* Nome
* Idade
* Disciplina preferida

O programa exibe:

* O nome do primeiro aluno da lista
* A disciplina preferida do último aluno

A mensagem é mostrada utilizando `alert()`.

---

## 💻 Código

```javascript
let alunos = [
    {nome: "Khyara Liz", idade: "16", diciplinaPreferida: "Artes"},
    {nome: "Sophia", idade: "15", diciplinaPreferida: "Artes"},
    {nome: "Rafael", idade: "16", diciplinaPreferida: "Educação Física"},
    {nome: "Guilherme", idade: "15", diciplinaPreferida: "Matematica"},
    {nome: "Gabriela", idade: "16", diciplinaPreferida: "Português"}
]

alert(
    "Primeiro aluno: " + alunos[0].nome +
    "\nÚltima disciplina: " + alunos[4].diciplinaPreferida
);
```

---

## ⚙️ Como funciona

### Array de Objetos

O array `alunos` armazena vários objetos.

Exemplo de um objeto:

```javascript
{
    nome: "Khyara Liz",
    idade: "16",
    diciplinaPreferida: "Artes"
}
```

---

## 📌 Acessando os dados

### Primeiro aluno

```javascript
alunos[0].nome
```

* `alunos[0]` → primeiro aluno do array
* `.nome` → pega o nome do aluno

---

### Última disciplina

```javascript
alunos[4].diciplinaPreferida
```

* `alunos[4]` → último aluno do array
* `.diciplinaPreferida` → pega a disciplina preferida

---

## 🖥️ Saída esperada

```text
Primeiro aluno: Khyara Liz
Última disciplina: Português
```

---

## 🚀 Tecnologias utilizadas

* JavaScript

---

## 👩‍💻 Autora

KHYARA LIZ NABEIRO DOS SANTOS

---

## 🎉 GIF

![GIF divertido](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExZmxxeDkxajZmOGR3cnRnZjJwZHFmYjZ1aW81Zzg4ODAybGJrbGgwNCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/OLPQ6z2hlHmwFc4Hso/giphy.gif)
