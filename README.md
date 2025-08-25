# COMPLIANCE-QUALITY-ASSURANCE-TESTS-CP04

- Francesco M Di Benedetto
- RM557313

## Estrutura

- src/main/java/br/com/fiap/apdex/Apdex.java → Classe principal
- src/test/java/br/com/fiap/apdex/ApdexTest.java → Classe de testes

## APDEX Calculator

Projeto em Java para cálculo do índice **Apdex (Application Performance Index)**.

## Definição

O Apdex é uma métrica que avalia a satisfação do usuário em relação ao tempo de resposta de aplicações, com valores variando de 0 a 1:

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
