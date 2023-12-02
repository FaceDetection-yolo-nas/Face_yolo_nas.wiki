# Análise do Parâmetro Optimizer

## Biblioteca Utilizada

O algoritmo foi implementado utilizando a biblioteca PyTorch.

## Optimizers Disponíveis

1.  **Adam**
    
    -   Rápida convergência.
    -   Combinação dos modelos Momentum e RMS_PROP.
2.  **Stochastic Gradient Descent (SGD)**
    
    -   Boa generalização.
    -   Alternativa viável ao Adam.
3.  **AdamW**
    
    -   Similar ao Adam.
    -   Destaque: Aprimora a generalização.
4.  **RMS_PROP**
    
    -   Convergência eficaz.
    -   Questões de velocidade que demandam testes para avaliar o desempenho.
5.  **RMSpropTF**
    
    -   Versão TensorFlow do RMS_PROP.
    -   Alteração principal: Acúmulo de Momentum.
6.  **Lamb**
    
    -   Eficiente em CNNs como RESNET-50 e BERT.
    -   Redução significativa no processamento do BERT (de 3 dias para 76 minutos).
7.  **Lion**
    
    -   Desenvolvido pela Google.
    -   Inspirado no comportamento de populações de leões.
    -   Aplicável a problemas complexos como rotas de trânsito, classificação de texto e análise de interesses comuns.
8.  **Optimizer Customizado**
    

## Proposta de Optimizer

A sugestão é realizar testes com SGD, AdamW e Lamb, comparando os resultados com o Adam. Buscar um equilíbrio entre velocidade e desempenho.

## Fontes

-   [Deci SuperGradients Documentation](https://docs.deci.ai/super-gradients/latest/documentation/source/optimizers.html)
-   [YouTube Video on Optimizers](https://youtu.be/rQ-BePyJK0E?si=P1N1iIRloqpJGIHc)
-   [An overview of gradient descent optimization algorithms](https://www.ruder.io/optimizing-gradient-descent/)
-   [Demon: Deep Exploration via Mode Regularized Optimal Newton](https://johnchenresearch.github.io/demon/?ref=ruder.io)
-   [Comparison of Optimizers](https://shaoanlu.wordpress.com/2017/05/29/sgd-all-which-one-is-the-best-optimizer-dogs-vs-cats-toy-experiment/)
-   [A Visual Explanation of Gradient Descent Methods](https://towardsdatascience.com/a-visual-explanation-of-gradient-descent-methods-momentum-adagrad-rmsprop-adam-f898b102325c)
-   [AdamW Documentation](https://wiki.cloudfactory.com/docs/mp-wiki/solvers-optimizers/adamw#:~:text=AdamW%20is%20very%20similar%20to,AdamW%20fixes%20this%20implementation%20mistake.)
-   [PyTorch Optimizers Documentation](https://pytorch.org/docs/stable/optim.html)
-   [SGD - All Which One Is the Best Optimizer](https://static.aminer.cn/upload/pdf/35/538/1411/5d0b006f8607575390fc5658_5.pdf)
-   [Optimization Methods for Large-Scale Machine Learning](http://www.cs.toronto.edu/~tijmen/csc321/slides/lecture_slides_lec6.pdf)
-   [A Gentle Introduction to Optimization](https://www.sciencedirect.com/science/article/pii/S2212017312005610?via%3Dihub)
-   [Optimization in Machine Learning](https://link.springer.com/chapter/10.1007/978-981-15-2133-1_5)