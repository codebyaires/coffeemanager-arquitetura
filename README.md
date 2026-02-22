# ☕ CoffeeManager - Arquitetura e Engenharia de Software

Este repositório contém toda a concepção arquitetural, modelagem de dados, regras de negócio e documentação técnica do **CoffeeManager**, um sistema de gestão integrada para cafeterias. 

> **Nota:** Este projeto foca puramente na fase de **Engenharia de Requisitos e Arquitetura de Software**, demonstrando como estruturar um sistema robusto antes de escrever código em produção. A documentação técnica foi desenhada prevendo uma implementação baseada em Node.js (CLI) e banco de dados MySQL.

## 🎯 Visão Geral do Sistema
O sistema foi projetado para automatizar operações críticas e evitar perdas operacionais, incluindo:
- Gestão de Vendas, Caixa e Controle de Estoque com baixa automática.
- Gestão de Clientes e Usuários, com rigoroso controle de permissões entre os perfis de Administrador, Gerente e Atendente.
- Automação de Produção, orquestrando a comunicação de status entre o Front-end do caixa e o Back-end da cozinha.

## 🏗️ Modelagem e Diagramação (UML)
Para garantir a integridade das operações, o projeto baseia-se nos seguintes artefatos visuais:
- **Diagrama de Classes & Estrutura de Dados:** Mapeamento detalhado de entidades essenciais como Usuario, Produto, Caixa, Venda, Cliente e MovimentacaoEstoque.
- **Diagramas de Sequência:** Fluxo de requisições, respostas (REST) e transações de banco para as etapas de Entrada, Processamento e Saída nos módulos de Vendas e Produção.
- **Diagrama de Atividades:** Visão macro de todo o fluxo de atendimento, desde o início do preparo até a entrega via senha de retirada e geração do comprovante.

## 🗄️ Arquitetura de Banco de Dados
A modelagem de dados foi estruturada para um banco relacional, garantindo consistência transacional (ACID). 
- **Modelo Físico (DBA):** Estruturação completa de tabelas com chaves estrangeiras e tipagem rigorosa de dados (ex: `DECIMAL(10,2)` para valores financeiros).
- O esquema suporta relatórios financeiros completos, sistema de pontos de clientes e rastreabilidade através de um Log de Ações para auditoria de operações sensíveis.

![Modelo Físico do Banco de Dados](./assets/modelo_fisico_banco.png)

## 📜 Regras de Negócio e Requisitos
O comportamento técnico do sistema atende a um catálogo de 12 Regras de Negócio (RN) e 20 Requisitos Funcionais (RF), destacando-se:
- **RN-05:** Baixa automática do estoque imediatamente após a confirmação do pagamento de uma venda.
- **RN-02 e RN-04:** Mecanismos de proteção financeira, que impedem o cadastro de preço de venda inferior ao custo e bloqueiam descontos manuais acima de 10%.
- **RN-10:** Auditoria obrigatória que grava logs com data, hora e usuário para ações críticas (como cancelamentos e ajustes manuais).

## 💻 Documentação Técnica (CLI em Node.js)
O projeto contempla também o guia técnico de implementação para uma interface de linha de comando (CLI):
- **Padrão MVC Simplificado:** Separação clara de responsabilidades com módulos dedicados para Autenticação (`auth.js`), Vendas (`venda.js`), Relatórios (`relatorio.js`), etc.
- **Resiliência e Performance:** Utilização de pool de conexões assíncronas (`mysql2/promise`) e tratamentos rigorosos de erros (Try-catch) para manter a integridade do sistema no terminal.

---
*Projeto desenvolvido focado em boas práticas de engenharia de software e análise de sistemas estruturada.*