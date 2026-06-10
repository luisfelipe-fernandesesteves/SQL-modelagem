# 🗄️ SQL / ESSENCIAL

<p align="center">
  <img src="https://img.shields.io/badge/SQL-Banco%20de%20Dados-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/MySQL-Database-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/PostgreSQL-Database-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/SQLite-Database-green?style=for-the-badge">
</p>

## 📖 Sobre

Repositório criado para armazenar exemplos e exercícios de SQL, contendo comandos básicos para criação, alteração e gerenciamento de tabelas em bancos de dados relacionais.

---

## 🚀 Criando uma Tabela

```sql
CREATE TABLE usuarios (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    idade INT,
    data_cadastro TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
