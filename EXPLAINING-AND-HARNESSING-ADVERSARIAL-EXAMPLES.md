Dynamic range라는 것이 있다. Dynamic range는 가장 밝은 밝기와 가장 어두운 밝기의 비율이라고 볼 수 있는데 실제 사물이 우리 눈을 통해 인식되는 측면에서 보면 가장 밝은 영역과 가장 어두운 영역의 표현은 무한대에 가깝다. 그러나 디지털 이미지의 경우 주로 한 pixel당 8bits를 사용하는데 이 경우에 2^8=256개의 회색이 존재한다. 가장 밝은 곳 위주로 단계를 나누어 표현하면 어두운 부분을 표현할 수 없게 되고 가장 어두운 곳 위주로 단계를 나누어 표현하면 밝은 부분을 표현할 수 없게 된다. 그래서 Dynamic range가 1/255 이하인 정보는 모두 버려진다.

 많은 경우에 the precision of an individual input feature은 제한되어있기 때문에 input x와 input ~x = x + ŋ이 주어졌을 때, ŋ이 the precision of the features(e)보다 작다면 classifier가 x와 ~x을 같다고 분류할 것이다. 
 weight vector w와 adversarial example ~x의 관계를 다음과 같다.

 w^T~x = w^Tx + w^Tŋ. 

 adverarial perturbation은 the activation이 w^Tŋ에 의해 일어나게 한다. 이 때 ŋ = sign(w)를 함으로써 the max norm constraint에 따라 최대화 할 수 있다. 만약 w가 n 차원이고 평균이 m이라면 the activation은 emn에 의해 증가할 것이다. n에 의한 perturbation은 n과 함께 선형적으로 증가한다. 

 θ를 model의 parameters로, x를 model의 input으로, y를 x와 관련된 타겟으로, J(θ, x, y)를 neural network에 사용된 cost라고 한다면
 
 ŋ = esign(∇xJ(θ,x,y))

 여기서 e가 크면 클수록 pertubation이 커지고 잘못 분류될 가능성이 커지지만 사람의 눈으로 봤을 때 이상함을 느끼는 것도 커진다. 
 fast gradient sign method에 기반을 둔 adversarial objective function을 트레이닝에 사용할 경우 effective regularize가 가능하다는 것을 발견했다.  

~J(θ,x,y) = αJ(θ,x,y) + (1 - α)J(θ, x + esign(∇xJ(θ,x,y)))
 실험에서 α을 0.5로 사용해서 adversarial trainning을 시킬 경우 adversarial example에 대해 robust해졌다. 




https://arxiv.org/pdf/1412.6572.pdf