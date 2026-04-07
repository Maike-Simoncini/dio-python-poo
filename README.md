# 🏦 Sistema Bancário em POO

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Paradigma](https://img.shields.io/badge/Paradigma-POO-blue?style=for-the-badge)
![Arquitetura](https://img.shields.io/badge/Arquitetura-UML-orange?style=for-the-badge)

## 📌 Visão Geral
Este projeto representa a evolução de um sistema bancário simples para uma estrutura robusta baseada em **Programação Orientada a Objetos (POO)**. O desafio, proposto pela **Digital Innovation One (DIO)**, foca na aplicação prática de conceitos de engenharia de software para criar um código escalável, organizado e de fácil manutenção.

## 🏗️ Modelagem do Sistema (UML)
A arquitetura do sistema foi baseada no diagrama de classes abaixo, que define as responsabilidades e os relacionamentos entre os componentes:

![Diagrama UML do Sistema](./docs/diagrama.png)

### Conceitos de POO Aplicados:
* **Herança:** `PessoaFisica` herda características de `Cliente`, e `ContaCorrente` estende a funcionalidade de `Conta`.
* **Polimorfismo:** O método `sacar` é sobrescrito em `ContaCorrente` para incluir validações específicas de limite e quantidade de transações.
* **Encapsulamento:** Uso de propriedades (`@property`) para proteger o estado interno dos objetos (ex: saldo, histórico).
* **Abstração:** Implementação de uma interface (`Transacao`) via classes abstratas (`abc`), garantindo que qualquer tipo de transação siga o mesmo contrato.

## 🚀 Funcionalidades
- [x] **Cadastro de Clientes:** Vinculação de usuários por CPF e endereço.
- [x] **Múltiplas Contas:** Suporte para que um único cliente possua diversas contas correntes.
- [x] **Depósitos e Saques:** Processamento de transações com validações rigorosas.
- [x] **Histórico de Transações:** Registro cronológico de todas as operações realizadas.
- [x] **Extrato Dinâmico:** Visualização detalhada das movimentações e saldo atualizado.

## 🛠️ Tecnologias e Ferramentas
- **Linguagem:** Python 3.10+
- **Módulos:** `abc` (Abstract Base Classes), `datetime`, `textwrap`.
- **Modelagem:** UML (Unified Modeling Language).

## 📂 Como executar o projeto
1. Clone este repositório:
   
   git clone [https://github.com/Maike-Simoncini/dio-python-poo.git](https://github.com/Maike-Simoncini/dio-python-poo.git)
   
2.  Acesse o diretório:
    ```bash
    cd dio-python-poo
    ```

3.  Execute o script:
    ```bash
    python sistema_bancario_poo.py
    ```
    
## 👨‍💻 Autor

**Maike Simoncini da Silva** 
*Tecnólogo em Análise e Desenvolvimento de Sistemas*
[linkedin](https://www.linkedin.com/in/maike-simoncini-da-silva-9769b2287)