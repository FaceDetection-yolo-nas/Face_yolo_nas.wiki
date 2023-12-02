


Training Parameters tratados à fundo:

-   initial_lr/lr_mode/cosine_final_lr_ratio (Learning Rate);
    
-   loss : PPYoloELoss
    

  

----------

  

Representando a taxa de aprendizado inicial do programa, “initial_lr” controla a quantidade de passos que devem ser efetuados pelo otimizador durante o treinamento. O ajuste preciso desse valor é de suma significância justamente por, em casos de sua variação numérica oscilar para extremos, ele ocasionar na convergência do modelo caso a taxa seja muito alta, e na lentidão do processo caso contrário.

![](https://lh7-us.googleusercontent.com/9QCsKYT8Bt9LB-9dAYVjqvTB_3B_5QK0pdLs9QbTAtmrvuWgIPKnOGpD-3Uwy63CPZ-mXz1T13lgg-qNwd0GhXslqZIt5lyjg22ZLTrdb2OC91PawEjuKlsmj770SelobvqPjM_2EElzw-OJ0wHi_GM)

Para complementar esse hiperparâmetro, o uso de um “Learning Rate Scheduler” é recomendável, sendo esse um método que ajusta a taxa de aprendizado de acordo com a progressão e os resultados adquiridos conforme o processo de treinamento, tendo um valor característico como um número positivo abaixo de 1.0. Esse fator é responsável por auxiliar o modelo em efetuar grandes atualizações no começo do treinamento e em sessões onde os parâmetros possuem valores indesejados e, mesmo quando os parâmetros estão próximos a seus valores desejados, ainda assim permite mais aperfeiçoamento do modelo. Para tal, existem três grandes modelos de “Learning Rate Schedulers” disponíveis para uso. O adotado no programa original se trata do “Cosine Annealing”, como pode-se perceber na linha de código abaixo:

“lr_mode”:”cosine”

Operando através da lógica matemática implementada por um cosseno, com a taxa de aprendizado decrescendo conforme dita uma função de cosseno, começando por uma taxa máxima e abaixando até o mínimo.

No tocante de outras formas de “schedulers” de taxas de aprendizado, os outros dois grandes representantes são:

-   “Step Decay” - Reduz a taxa de aprendizado de acordo com um fator constante de um número de épocas em épocas pré-definido. Por exemplo, uma estratégia clássica em sua implementação é cortar pela metade, à cada dez épocas, a taxa de aprendizado do modelo.
    
-   “Exponential Decay” - Como aludido pelo nome, o modelo demonstra uma queda exponencial na taxa de aprendizado conforme o número de épocas aumenta.
    

Referente ainda ao Cosine Annealing, a técnica tem taxas de aprendizado inicial e final pré-definidas, com o inicial sendo a que o modelo possui no início do treinamento e a final sendo a qual o modelo converge ao término de um ciclo completo no fim, auxiliando na tarefa de evitar oscilações bruscas durante o processo de treinamento. No código o último valor referido pode ser visualizado a partir da seguinte linha de código:

cosine_final_lr_ratio": 0.05

  

Dentre seus principais benefícios, se destacam:

-   Velocidade de treinamento melhorada - Permite uma convergência mais rápida da rede por seu início conter uma taxa de aprendizado consideravelmente alta por padrão, permitindo atualizações de maiores tamanhos no começo do processo e, em fases posteriores, um refinamento no seu peso e uma convergência precisa para a solução mais refinada possível;
    
-   Melhor otimização - Por explorar diferentes seções dos espaços de pesos (Essencialmente o espaço que detém os parâmetros da rede neural), é possível para o modelo atingir uma melhor otimização conforme a passagem do tempo, incrementando a velocidade e acurácia;
    
-   Robustez para hiperparâmetros - Ao contrário de outras técnicas de “Learning Rate Schedule”, o “Cosine Annealing” é mais robusto que suas contrapartes que exigem um controle preciso dos hiperparâmetros como taxa de aprendizado, tamanho do passo, tamanho do ciclo e assim em diante, assim podendo ser implementado com menor escolha de hiperparâmetros, salvando tempo e recursos.
    

  
  

----------

  

Na mesma tangente de fatores que auxiliam na otimização do modelo, a função de perda (PPYoloELoss no código) é específica para o modelo YOLO em questão, com seus parâmetros exibidos na programação sendo:

-   use_static_assigner=False - Este é um parâmetro que controla se um "assigner" estático deve ser usado. Um "assigner" é responsável por associar as caixas delimitadoras (bounding boxes) preditas às caixas delimitadoras verdadeiras durante o treinamento. O valor False indica que não está sendo usado um "assigner" estático.
    
-   num_classes=len(dataset_params['classes']) - Define o número de classes no conjunto de dados. O número de classes é obtido do parâmetro dataset_params['classes'], que contém informações sobre as classes presentes nos dados.
    
-   reg_max=16 - Este é um parâmetro relacionado ao treinamento da rede para a detecção de objetos. Está relacionado ao limite máximo para a regularização (regulação) utilizada durante o treinamento. Dessa forma, se relaciona às “Regression bins”, que determinam a predição das coordenadas da caixa delimitadora ao invés de classificar regiões na imagem.
    

  

Outros parâmetros consideráveis, mas não incorporados no código em seu formato base são:

-   use_varifocal_loss - Determina a implementação, ou falta da mesma, da função de perda para a tarefa de classificação do modelo. Escolhendo entre “Varifocal loss” e “Focal loss”, a primeira reduz o impacto de classes muito predominantes, reduzindo o peso de predições corretas para classes com altas probabilidades, assim focando nas predições incertas, enquanto a segunda ajusta dinamicamente os pesos das amostras durante a amostra com base na dificuldade percebida, assim buscando projetar um melhor desempenho em casos de objetos pequenos e de difícil detecção;
    
-   classification_loss_weight - O parâmetro controla o peso atribuído ao componente de perda relacionada à classificação de objetos;
    
-   iou_loss_weight - Métrica comumente usada em detecção de objetos para avaliar a sobreposição entre a caixa delimitadora prevista e a verdadeira caixa delimitadora do objeto em questão;
    
-   dfl_loss_weight - Ilustra a perda dinâmica de recursos, adaptando pesos durante o treinamento para enfatizar características desejadas específicas das amostras.
    

  

A importância da função de perda e reajuste de seus parâmetros, então, se faz evidente em seu papel como um guia para o ajuste de outros parâmetros mais generalizados no processo de treinamento, garantindo que os padrões incorporados pelo modelo são relevantes e obtenham previsões precisas.

## Bibliografia

- [A Very Short Visual Introduction to Learning Rate Schedulers with Code](https://medium.com/@theom/a-very-short-visual-introduction-to-learning-rate-schedulers-with-code-189eddffdb00)

- [How to Choose a Learning Rate Scheduler](https://neptune.ai/blog/how-to-choose-a-learning-rate-scheduler#:~:text=A%20Learning%20rate%20schedule%20is,iterations%20as%20the%20training%20progresses.)

- [Cosine Annealing](https://serp.ai/cosine-annealing/)

- [Deci.ai Documentation on PPYoloELoss](https://docs.deci.ai/super-gradients/latest/docstring/training/losses.html#latest.src.super_gradients.training.losses.ppyolo_loss.PPYoloELoss)
