# APDEX INDEX CALCULATOR - CP04

- Francesco M Di Benedetto
- RM557313

## Estrutura do Projeto

- src/main/java/br/com/fiap/apdex/Apdex.java → Classe principal de cálculo
- src/test/java/br/com/fiap/apdex/ApdexTest.java → Classe de testes automatizados

## Sobre o Projeto

Este projeto acadêmico em Java implementa o cálculo do índice **Apdex (Application Performance Index)**, utilizado para medir a satisfação do usuário em relação ao desempenho de aplicações.  
O trabalho foi desenvolvido como exercício prático para a disciplina _Compliance, Quality Assurance & Tests_, com foco em boas práticas de programação e testes unitários.

## Definição

O índice Apdex varia de **0 a 1**, sendo interpretado da seguinte forma:

- 0.94 – 1.00 → Excelente
- 0.85 – 0.93 → Bom
- 0.70 – 0.84 → Razoável
- 0.50 – 0.69 → Ruim
- 0.00 – 0.49 → Inaceitável

**Fórmula:**  
Apdex = (Satisfeitas + (Toleráveis / 2)) / Total de Amostras

## Requisitos

- Java 17
- Maven
- JUnit 5

## Objetivo

A proposta é praticar:

- Implementação de métricas de qualidade de software;
- Escrita de testes unitários com JUnit 5;
- Organização de projeto em padrão Maven.
