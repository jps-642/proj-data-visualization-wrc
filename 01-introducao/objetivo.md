# Sobre o Projeto

## Introdução

Este repositório reúne meu trabalho de conclusão da disciplina de Visualização de Dados, integrante do MBA em Engenharia de Dados. O objetivo deste trabalho é a implementação de conceitos e boas práticas de visualização de dados em um projeto acadêmico. O dataset escolhido foi o de vencedores da corrida de rally WRC, contendo o histórico de 1977 até 2026. Escolhi essa temática porque sou amador das corridas de rally. Vejo as competições como uma forma de cada equipe colocar à prova a engenhosidade de suas criações e exigir o máximo de habilidade de cada piloto. Esse projeto também foi uma forma que encontrei para aprender um pouco mais sobre as corridas de rally.

## Dataset

Esse foi o dataset utilizado para desenvolver o projeto: [dataset](https://github.com/jps-642/proj-data-visualization-wrc/blob/main/01-introducao/wrc-winners-dataset.csv).

## Objetivo

O desenvolvimento do projeto foi guiado por duas perguntas principais. Para seleção das perguntas foi utilizado como critério os níveis de cardinalidade dos atributos. Pois quanto maior a cardinalidade dos atributos, mais difícil é criar visualizações. Isto se torna ainda mais complexo de gerenciar quando a alta cardinalidade de um atributo é combinada a outro atributo, geralmente criando um problema de maldição da dimensionalidade.

### Critérios:

| cardinalidade_atributo_por_total_registros | complexidade_plotagem |
|--------------------------------------------|-----------------------|
| < 25%                                      | Baixa                 |
| >= 25% e < 70%                             | Média                 |
| >= 70%                                     | Alta                  |

### Perguntas levantadas

| pergunta                                                      | natureza_pergunta | atributo_principal  | cardinalidade_atributo | cardinalidade_atributo_por_total_registros | complexidade_plotagem | ord_complexidade_plotagem |
|---------------------------------------------------------------|-------------------|---------------------|------------------------|--------------------------------------------|-----------------------|---------------------------|
| A nacionalidade do piloto tem alguma relação com as vitórias? | Descritiva        | driver_nationality  | 10                     | 20%                                        | Baixa                 | 1                         |
| O que os pilotos vencedores tem em comum?                     | Descritiva        | driver              | 23                     | 46%                                        | Média                 | 2                         |
| Como mudou a concentração de títulos ao longo dos anos?       | Descritiva        | wrc_season          | 50                     | 100%                                       | Alta                  | 3                         |
| Como mudou o domínio dos países ao longo dos anos?            | Descritiva        | wrc_season          | 50                     | 100%                                       | Alta                  | 3                         |

Embora fosse possível, agrupar registros dentro de categorias para diminuir o a cardinalidade do atributo wrc_season, agrupando por exemplo por décadas, ainda sim, cada década continuaria tendo 10 registros diferentes de vitórias, fazendo com que contar uma história usando o histórico estivesse suscetível novamente ao nível de cardinalidade anterior, onde cada linha é um registro. Isto tornaria particularmente difícil contar uma história dos 50 anos de competição utilizando recursos de visualização de dados. Por esta razão, optei por evitar níveis de complexidade que dificultassem responder aos questionamentos selecionados.
