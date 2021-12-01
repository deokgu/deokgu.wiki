<!-- <details><summary>Deep Learning</summary> -->

<br>

## [참고](https://github.com/deokgu/ai-tech-interview/blob/main/answers/3-deep-learning.md#1)
<br>

### Q 1. 딥러닝은 무엇인가요? 딥러닝과 머신러닝의 차이는?
- 인공신경망 기반의 모델로, 비정형 데이터로부터 특증 추출 및 판단까지 기계가 한 번에 수행하는것, 머신러닝은 어떤 특징을 추출할지 사람이 직접 분석하고 판단하는 반면, 딥러닝은 기계가 자동으로 학습하려는 데이터에서 특징을 추출하여 학습한다 따라서 크게는 사람의 개임에 따라서 나뉜다.

```
    👀 인공신경망: 뉴련의 연결 구조를 본떠 만든 네트워크 구조
```
<br><br>

### Q 2. Cost Function과 Activation Function은 무엇인가요?
- Cost Fucntion은 예측 값과 데이터 값의 차이에 대한 함수를 Cost Function(MSE, CrossEntropy)라 한다. Activation Function은 선형 모델을 비선형 모델로 만들어 주는 함수이다.
```
    👀 Activation Function의 종류: Sigmoid, ReLU, tanh, Leaky ReLU, Maxout, ELU
```

<br><br>

### Q 3. Tensorflow, PyTorch 특징과 차이가 뭘까요?
- Tensorflow는 Define and Run이고, Pytorch는 Define by Run이다. 
- 그래프 구현과정에서 Tensorflow는 static grpah이고, PyTorhc는 dynamic grpah이다.
```
    👀 Define and Run (Tensorflow): 코드를 직접 돌리는 환경인 세션을 만들고, placeholder를 선언하고 이것으로 계산 그래프를 만들고(Define), 코드를 실행하는 시점에 데이터를 넣어 실행하는(Run) 방식으로 이는 계산 그래프를 명확히 보여주면서 실행시점에 데이터만 바꿔줘도 되는 유연함을 장점으로 갖지만, 그 자체로 비직관적이다.

    👀 Define by Run (PyTorch): 선언과 동시에 데이터를 집어넣고 세션도 필요없이 돌리면 되기때문에 코드가 간결하고 난이도가 낮은 편이다.
```
<br><br>

### Q 4. Data Normalization은 무엇이고 왜 필요한가요?
- 데이터 정규화는 입력되는 데이터간의 분포를 조절하여 균일하게 만드는 방법이고, 필요한 이류로는 학습속도가 개선되며, 오버피팅을 억제하며, 좋은 선능을 보여 사용합니다. 



<br><br>


### Q 9. 볼츠만 머신은 무엇인가요?
- 볼츠만 머신은 가시층(Visible Layer)와 은닉층(Hidden Layer), 총 두 개의 층으로 신경망을 구성하는 방법이다. 볼츠만 머신은 모든 뉴런이 연결되어 있는 완전 그래프 형태이며, 제한된 볼츠만 머신(RBM)에서는 같은 층의 뉴런들은 연결되어 있지 않은 모양이다. 기본적으로 단층구조이며, 확률 모델이다. 분류나 선형 회귀 분석 등에 사용될 수 있다. 특히 DBN(Deep Belief Network)에서는 RBM들을 쌓아올려, 각 볼츠만 머신을 순차적으로 학습시킨다.
- 확률분포를 학습하기 위해 만들어졌다.

```
    👀 최대우도법(Maximum Likelihood Estimation, MLE): 모수적인 데이터 밀도 추정 방법으로써 파라미터로 구성된 어떤 확률 밀도 함수 P(x|θ)에서 관측된 표본 데이터 집합을  x=(x1,x2,x3 --- xn)이라 할때, 이 표본들에서 파라미터 θ = (θ1, --- , θm)를 추정 하는 방법이다.

    👀 경사하강법: 함수 값이 낮아지는 방향으로 독립 변수 값을 변형시켜가면서 최종적으로는 최소 함수 값을 갖도록 하는 독립 변수 값을 찾는 방법이다.

```
<br><br>


### Q 10. TF, PyTorch 등을 사용할 때 디버깅 노하우는?
    중요한 데이터가 바뀌는 지점에 breakpoint를 두고, 확인 하는 방법. 또는 대처방안, logging을 잘 정리하여 디버깅에 유용하게 작용하도록 정리한다.(logging: tensorboard, wandb)

</details>