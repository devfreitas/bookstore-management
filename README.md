# Sistema de Gerenciamento de Livros

Este projeto é um **Sistema de Gerenciamento de Livros** desenvolvido em Python, com foco na manipulação de dados em um banco de dados **Oracle**. Ele implementa todas as operações CRUD (Create, Read, Update, Delete) de forma interativa via console (CLI).
O principal destaque do sistema é sua flexibilidade na **visualização e filtragem de dados**, permitindo buscas por texto, por valores numéricos com operadores relacionais e a **exportação dos resultados** para arquivos **CSV** ou **Excel**.

## Tecnologias Utilizadas

* **Linguagem:** Python
* **Banco de Dados:** Oracle (via `oracledb`)
* **Bibliotecas Principais:**
    * `oracledb`: Para conectar e interagir com o banco de dados Oracle.
    * `pandas`: Utilizada para a criação e exportação dos dados para o formato Excel (`.xlsx`).
    * `csv`: Utilizada para a exportação dos dados para o formato CSV.
    * `datetime`: Para manipulação e formatação das datas de publicação.

## Instalação e Configuração

### 1. Pré-requisitos

Certifique-se de ter o Python instalado e acesso a um banco de dados Oracle.

### 2. Instalação das Dependências

Instale as bibliotecas necessárias usando `pip`:

**pandas**
```bash
pip install pandas
```
**oracledb**
```bash
pip install oracledb
```
**openpyxl**
```bash
pip install openpyxl
```

# Versões
Este repositório contém diversas versões do sistema. O arquivo principal e mais recente, que implementa todas as funcionalidades descritas, é: [Main.py](https://github.com/devfreitas/bookstores-management/main.py)

> **Dica:** Para acessar outras versões, explore o diretório raiz do repositório e explore /Previous-versions.

## License
Este projeto foi desenvolvido para fins educacionais como parte do curso de Análise e Desenvolvimento de Sistemas pela FIAP.