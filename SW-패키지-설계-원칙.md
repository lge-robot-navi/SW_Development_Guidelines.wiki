# 패키지 응집도 cohesion
### CCP
* Common Closure Principle : 관련된 클래스들끼리 묶음
### CRP
* Common Reuse Principle : 변경시 단일패키지에만 영향 (타 패키지에 영향 X)
### REP
* Reuse/Release Equivalency Principle : 재사용 단위 == 릴리즈 단위
예) ![](https://upload.wikimedia.org/wikipedia/commons/b/bc/Deployment_Model_Structure.PNG)


# 패키지 연결 coupling
### ADP
* Acyclic Dependencies Principle : 패키지간 의존성 순환 X
  * 문제점
    * ![](https://github.com/lge-robot-navi/SW_Development_Guidelines/blob/master/images/sw_architecture/adp_1.png)
  * 해결 방안
    * ![](https://github.com/lge-robot-navi/SW_Development_Guidelines/blob/master/images/sw_architecture/adp_2.png)
    * ![](https://github.com/lge-robot-navi/SW_Development_Guidelines/blob/master/images/sw_architecture/adp_3.png)
### SDP
* Stable Dependencies Principle : 안정적인 패키지에 의존
  * ![](https://github.com/lge-robot-navi/SW_Development_Guidelines/blob/master/images/sw_architecture/sdp.png)
### SAP
* Stable Abstraction Principle : 추상화