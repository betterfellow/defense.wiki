# VAE, 공격, 방어 방식 및 논문 정리.

## VAE
* Adversarial Autoencoder 
    * [GAN과 같은 방식의 AUtoencoder. dAE와 VAE와의 차이점을 잘 기술. 구현 또한 pytorch기반](https://blog.paperspace.com/adversarial-autoencoders-with-pytorch/)
* pytorch 기반 GAN, VAE 통합 모듈
    * [수많은 GAN, VAE가 pytorch 기반으로 작성되어 있다.](https://github.com/wiseodd/generative-models)
## 공격
* Universal adversarial perturbation 
    * [Image classifier를 붕괴시키는 한 장의 noise filter를 만드는 방식](http://openaccess.thecvf.com/content_cvpr_2017/papers/Moosavi-Dezfooli_Universal_Adversarial_Perturbations_CVPR_2017_paper.pdf)
* Code of Universal adversarial perturbation 
    * [python & tensorflow based](https://github.com/LTS4/universal)
* Black box attack
    * [구현 코드는 cleverhans에 구현되어 있다.](https://arxiv.org/abs/1602.02697)
## 방어

## 참고자료
* Cleverhans
    * [기본적인 공격, 방어 library](https://github.com/tensorflow/cleverhans/tree/master/cleverhans)
    * 논문 EXPLAINING AND HARNESSING ADVERSARIAL EXAMPLES https://arxiv.org/pdf/1412.6572.pdf
* Open AI blog
    * [공격, 방어에 대한 introduction](https://blog.openai.com/adversarial-example-research/)
