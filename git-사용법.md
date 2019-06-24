![](https://backlog.com/git-tutorial/kr/img/post/intro/capture_intro1_2_2.png)

# 초기 설정
## 사용자 정보 설정
  * git config --global user.name "<사용자명>"
  * git config --global user.email "<메일 주소>"


# 다운로드/업로드
## 다운로드
### 전체 가져오기
  * git clone "<github 프로젝트 경로>"
### 변경된 사항만 가져오기
  * git pull 또는 git pull "<저장소 repository>" "<브랜치 branch>"
    * 예) git pull origin master
  * ![](https://backlog.com/git-tutorial/kr/img/post/intro/capture_intro3_3_1.png)

## 브랜치 선택
git checkout [-b] "<브랜치 branch>"

## 업로드
### 파일 올리기
  * git add "<파일>" 또는 git add .
  * git commit -m "<설명>"
  * git push 또는 git push "<저장소 repository>" "<브랜치 branch>"
    * 예) git push -u origin master
  * ![](https://backlog.com/git-tutorial/kr/img/post/intro/capture_intro3_1_1.png)

## 버전 관리
### tag 붙이기
  * 방법 1) git tag v버전 
  * 방법 2) git tag -a v버전 -m"설명"
### tag 확인
  * git tag

# 참고 
* [누구나 쉽게 이해할 수 있는 Git](https://backlog.com/git-tutorial/kr/)
* [git tag](http://minsone.github.io/git/git-addtion-and-modified-delete-tag)
* [SWIT SW산업정보종합시스템 - git 가이드 v0.4](https://www.swit.or.kr/index.html)