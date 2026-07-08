# tabela-de-decisao-sistemadeemprestimo
# Levantamento de Cenários de Teste utilizando Tabela de Decisão

## 📖 Sobre o projeto

Este projeto tem como objetivo demonstrar a aplicação da técnica de **Tabela de Decisão** para o levantamento de cenários de teste de uma funcionalidade de **aprovação de empréstimo bancário**.

A técnica foi utilizada para identificar todas as combinações possíveis das regras de negócio, garantindo maior cobertura dos testes e reduzindo o risco de cenários não contemplados.

Além da tabela de decisão, foram elaborados os respectivos **casos de teste**, transformando cada regra identificada em cenários executáveis.

---

## 🎯 Objetivo

Aplicar a técnica de **Tabela de Decisão** para:

- Identificar as condições da funcionalidade;
- Mapear todas as combinações relevantes das regras de negócio;
- Definir o comportamento esperado para cada combinação;
- Elaborar casos de teste a partir da tabela construída.

---

## 📋 Regras de negócio

O sistema deve aprovar um empréstimo somente quando todas as condições abaixo forem atendidas:

- Cliente com idade igual ou superior a 18 anos;
- Renda mensal igual ou superior a R$ 3.000,00;
- Cliente sem restrições (nome não negativado);
- Valor solicitado menor ou igual a 10 vezes a renda mensal.

Caso qualquer uma dessas condições não seja atendida, o empréstimo deverá ser recusado.

---

## 🧪 Técnicas de teste aplicadas

- Levantamento de Cenários de Teste
- Tabela de Decisão
- Elaboração de Casos de Teste

---

