# TripleTen Sprint 6: Análise de Dados de Jogos de Videogame 🎮📊

Este repositório contém o projeto final da sexta sprint do curso de Análise de Dados da TripleTen. O objetivo foi analisar dados históricos de vendas de jogos de videogame de 1980 a 2016 para identificar padrões que determinam o sucesso de um jogo e planejar campanhas publicitárias para o ano seguinte.

## 📋 Contexto do Negócio
Trabalhando para a loja online "Ice", o desafio foi analisar dados de plataformas, gêneros, vendas por região (NA, EU, JP) e notas de críticos/usuários. O objetivo central é identificar quais plataformas estão em ascensão, quais gêneros são mais lucrativos e como as avaliações impactam as vendas, permitindo uma estratégia de marketing baseada em dados para 2017.

## 🛠️ Tecnologias e Ferramentas
*   **Python 3.x**
*   **Pandas:** Limpeza de dados, tratamento de tipos (como a conversão de 'TBD' em pontuações) e agregação.
*   **Matplotlib & Seaborn:** Criação de visualizações complexas como gráficos de caixa (boxplots) para vendas e gráficos de dispersão para correlação.
*   **SciPy (stats):** Realização de testes de hipóteses estatísticas para comparar médias de avaliações entre plataformas e gêneros.

## 🚀 Desafios Técnicos Superados
*   **Tratamento de Dados Incompletos:** Lidar com uma grande quantidade de valores ausentes em pontuações de críticos e usuários sem comprometer a integridade da análise.
*   **Análise de Ciclo de Vida de Plataformas:** Identificação do tempo médio que uma plataforma leva para surgir, atingir o pico e desaparecer do mercado.
*   **Perfil Regional do Consumidor:** Mapeamento das diferenças drásticas de preferência entre o mercado japonês (JP) e os mercados ocidentais (NA e EU).
*   **Testes de Hipóteses:**
    *   Verificação se as classificações médias dos usuários para as plataformas Xbox One e PC são as mesmas.
    *   Verificação se as classificações médias dos usuários para os gêneros Action e Sports são diferentes.

## 📊 Principais Insights
*   Identificação das plataformas mais promissoras para 2017 (PS4 e Xbox One).
*   Descoberta da baixa correlação entre avaliações de usuários e vendas reais, comparada a uma correlação moderada com avaliações de críticos.
*   Definição do perfil de "sucesso" para cada região, permitindo segmentação de anúncios.

## 📁 Estrutura do Repositório
*   `notebook.ipynb`: O notebook Jupyter com todo o processo de limpeza, análise exploratória (AED) e testes estatísticos.
*   `README.md`: Este arquivo com a apresentação do projeto.

---
*Este projeto faz parte da minha formação como Analista de Dados na TripleTen Brasil.*
