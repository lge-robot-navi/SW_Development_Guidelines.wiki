* [Home](https://github.com/lge-robot-navi/SW_Development_Guidelines/wiki)

* git 및 github 사용법
  * [git 사용법 - 파일 업로드/다운로드](https://github.com/lge-robot-navi/SW_Development_Guidelines/wiki/git-%EC%82%AC%EC%9A%A9%EB%B2%95)
  * [github 사용법 - 브랜치 관리](https://github.com/lge-robot-navi/SW_Development_Guidelines/wiki/github-%EC%82%AC%EC%9A%A9%EB%B2%95)

* [SW 개발 프로세스](https://github.com/lge-robot-navi/SW_Development_Guidelines/wiki/SW-%EA%B0%9C%EB%B0%9C-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4)

* SW 설계
  * 객체 지향 설계 원칙
    * 패키지 설계 원칙
      * 패키지 응집도 cohesion
        * CCP Common Closure Principle : 관련된 클래스들끼리 묶음
        * CRP Common Reuse Principle : 변경시 단일패키지에만 영향 (타 패키지에 영향 X)
        * REP Reuse/Release Equivalency Principle : 재사용 단위 == 릴리즈 단위
      * 패키지 연결 coupling
        * ADP Acyclic Dependencies Principle : 패키지간 의존성 순환 X
        * SDP Stable Dependencies Principle : 안정적인 패키지에 의존
        * SAP Stable Abstraction Principle : 추상화
    * 클래스 설계 원칙
        * SRP Single Responsibility Principle : 단일 목적용 클래스
        * OCP Open Closed Principle : 확장 가능 / 수정 X
        * LSP Liskov Substitution Principle : 하위 클래스 → 상위 클래스로 치환 가능
        * ISP Interface Segregation Principle : 관련있을 때만 의존
        * DIP Dependency Inversion Principle : 추상적인 것에 의존

* 코딩 스타일
  * [Python Coding Style](https://github.com/lge-robot-navi/SW_Development_Guidelines/wiki/Python-%EC%BD%94%EB%94%A9-%EC%8A%A4%ED%83%80%EC%9D%BC)
  * [C++ Coding Style](https://github.com/lge-robot-navi/SW_Development_Guidelines/wiki/C-%EB%B0%8F-C_plus_plus--%EC%BD%94%EB%94%A9-%EC%8A%A4%ED%83%80%EC%9D%BC)
