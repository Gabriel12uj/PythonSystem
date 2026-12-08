# Sistema Especialista — Triagem Automotiva

Sistema especialista desenvolvido em Python para realizar a **triagem inicial de sintomas automotivos** e sugerir orientações técnicas preliminares antes da avaliação presencial de um mecânico.

## Funcionalidades

- **Coleta guiada de sintomas:** perguntas objetivas (`s`/`n`) com fluxo ramificado dependendo se o motor liga ou não, além de validação contínua de entrada.
- **Motor de inferência (Encadeamento para Frente):** base de conhecimento com **20 regras (`R01` a `R20`)** cobrindo sistema de partida, freios, arrefecimento, injeção eletrônica, suspensão, direção, sistema elétrico, ar-condicionado, odores e vazamentos.
- **Regra de fallback (`R21`):** acionada automaticamente quando nenhuma falha específica é identificada a partir dos sintomas informados.
- **Módulo de explicação:** exibe quais regras foram ativadas e o passo a passo lógico adotado para chegar a cada conclusão.

## Tecnologias utilizadas

- **Python 3** (Programação Orientada a Objetos, funções `lambda`, estruturas de dados e tratamento de exceções)

## Como executar

1. Clone o repositório:
   ```bash
   git clone [https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git](https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git)
