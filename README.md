# Método de Monte Carlo - Aproximação do valor de Pi (π)

Este repositório contém uma implementação do **Método de Monte Carlo** desenvolvida em Python (Jupyter Notebook), cujo objetivo é calcular uma aproximação do valor da constante matemática Pi (π) através da geração de números aleatórios.

## 📝 Sobre o Projeto

O Método de Monte Carlo é uma abordagem estocástica que utiliza sequências de números aleatórios para resolver problemas de cálculo complexos. 

Neste código, a técnica consiste em introduzir um círculo (ou um quarto de círculo) dentro de uma forma geométrica simples (um quadrado). Ao sortear vários pontos com coordenadas aleatórias $(x, y)$, o algoritmo verifica através da função $F(x,y) = x^2 + y^2 - 1$ quais os pontos que se situam dentro do raio da circunferência.

Como a área do círculo é proporcional ao número de "acertos" (pontos que caem no seu interior), a razão entre os acertos e o total de pontos sorteados permite-nos estimar o valor de Pi. O algoritmo mostra que, à medida que a quantidade de pontos estocásticos aumenta, o resultado converge de forma cada vez mais precisa para o verdadeiro valor de Pi.

## 🚀 Funcionalidades do Código

- **Função `func(x, y)`**: Define a fronteira do círculo para a verificação das coordenadas.
- **Função `areaMC(a, b, M, f, n)`**: Lógica principal da simulação que realiza o sorteio de `n` pontos aleatórios e devolve o valor de Pi estimado.
- **Análise de Convergência**: Um ciclo que duplica progressivamente o número de iterações (de 20 até 1.280.000 pontos) e guarda os resultados.
- **Visualização Gráfica**: Uma plotagem em gráfico de linhas que compara visualmente a aproximação calculada ao longo das iterações com o valor exato de Pi (linha verde), evidenciando a eficácia da convergência.

## 🛠️ Tecnologias e Bibliotecas Utilizadas

- **Python 3**
- **NumPy**: Para a geração dos valores pseudoaleatórios (`np.random.uniform`) e a utilização da constante `np.pi`.
- **Matplotlib**: Para a plotagem gráfica dos dados (`matplotlib.pyplot`).

## ⚙️ Como Utilizar

1. Certifique-se de que possui um ambiente preparado para correr *Jupyter Notebooks* (pode utilizar o [JupyterLab](https://jupyter.org/), VS Code ou o [Google Colab](https://colab.research.google.com/)).
2. Faça download do ficheiro `EXERCMonteCarlo_UQ.ipynb`.
3. Caso execute num ambiente local, garanta que tem as bibliotecas necessárias instaladas:
   ```bash
   pip install numpy matplotlib
