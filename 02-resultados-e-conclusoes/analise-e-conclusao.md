# Story Telling

Para responder as perguntas de forma mais personalizada, foi criada uma apresentação: [Story Telling WRC](https://jps-642.github.io/proj-data-visualization-wrc/03-anexos/index.html).

# Resultados

### A nacionalidade do piloto tem alguma relação com as vitórias?

Os títulos estão concentrados em poucas nacionalidades, todas europeias: França e Finlândia somam 70% das 50 temporadas analisadas. Como o dataset registra apenas os campeões, não é possível compará-los com os pilotos que participaram e não venceram. Assim, os dados mostram concentração, mas não permitem afirmar que a nacionalidade influencia o resultado.

### O que os pilotos vencedores têm em comum?

O campeão típico é europeu, tem entre 9 e 17 anos de experiência (86% dos títulos), dirige um carro de tração integral (88%) e de carroceria hatchback (66%). Os dois últimos números refletem a evolução do esporte: a tração traseira venceu apenas até 1982, e o último campeão com sedan foi em 2003.

# Escolha das visualizações

- **Mapa (Capítulo 3):** permite verificar geograficamente, de forma intuitiva, de onde vêm os campeões.
- **Histograma (Capítulo 4):** é o visual mais adequado para mostrar a distribuição da experiência, pois evidencia onde as vitórias se concentram. As linhas tracejadas destacam a faixa de 9 a 17 anos.
- **Barras (Capítulos 5 e 6):** barras verticais para variáveis com menos de 7 categorias (tração e carroceria) e barras horizontais para 7 ou mais (nacionalidades e ranking de pilotos), favorecendo a leitura e a comparação.
- **Cards, ícones e imagens:** usados para comunicar os números principais e resumir os achados na conclusão.

# Desafios do projeto

O principal desafio foi a quantidade de fatores que precisam ser considerados em um projeto de dados: entender as informações disponíveis, conectar perguntas aos dados, escolher as visualizações adequadas e levar em conta como as pessoas interpretam o que veem.

**1. Definir o foco da análise**
- *Problema:* o dataset permitia muitos caminhos de exploração, com o risco de gráficos sem uma mensagem clara.
- *Solução:* defini o escopo e as perguntas centrais no início, o que orientou a análise e a escolha das visualizações.

**2. Controlar a complexidade visual**
- *Problema:* atributos com muitas categorias, ou combinados no mesmo gráfico, dificultam a leitura (cardinalidade e maldição da dimensionalidade).
- *Solução:* priorizei atributos com poucas categorias e evitei cruzamentos que poluíam os gráficos, como a análise por década. O foco do projeto foi a clareza e a fácil assimilação das informações, com cada visualização comunicando uma única mensagem.

**3. Considerar a percepção humana**
- *Problema:* fatores humanos e fisiológicos influenciam como interpretamos cores, formas e tamanhos, e um gráfico correto pode ser difícil de ler.
- *Solução:* usei poucas cores nos gráficos, eixos nomeados, títulos que já afirmam a conclusão e textos curtos de apoio. Também agrupei os temas por similaridade, dedicando um capítulo a cada característica dos campeões (nacionalidade, experiência, tração e carroceria). Assim, informações relacionadas ficam juntas, o que facilita a compreensão.

# Limitações

Os resultados descrevem padrões observados no histórico de campeões e não estabelecem relações de causalidade nem capacidade de previsão. Além disso, o dataset não inclui os pilotos que não venceram, o que impede comparar campeões com os demais participantes. A experiência segue a definição da coluna `driver_experience` do dataset.

# Conclusão do projeto

O histórico de 50 temporadas do WRC revela um perfil de campeão bem definido: europeu, experiente e ao volante de um carro de hatchback de tração integral. Mais do que o perfil em si, a análise mostra que tração e carroceria acompanham a evolução técnica do esporte, enquanto nacionalidade e experiência indicam a concentração dos títulos em poucos países e nomes.

O projeto também mostrou que visualizações simples e bem escolhidas (mapa, histograma e barras) comunicam esses padrões com mais clareza do que gráficos complexos. Por se tratar apenas de campeões, os resultados descrevem o passado e não servem para prever os próximos.
