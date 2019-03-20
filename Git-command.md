# git 시작하기 기본명령어!
`$git   `  
`$git --version  `  
`$mkdir gitfth   `  
`$cd gitfth  `  
`$git init  `    
현재 폴더를 버전관리한다.  

`$vim f1.txt  `
`$ls -l`  
`$cat f1.txt  `  
파일 내용 확인  

`$git add f1.txt  `  
git이 파일을 추적하도록 명령     

`git commit -am "commit message" `   
add와 commit 동시에 처리   

`$git status   `  
프로젝트 폴더의 상태를 확인  
   
`$git config --global user.name "자신의 닉네임"  `  
`$git config --global user.email "자신의 이메일"  `  
사용자 정보 수정    

`$git log -p   `  
로그에서 출력되는 버전 간의 차이점을 출력하고 싶을 때    
 
`$git diff '버전 id'..'버전 id2'  `   
버전 간의 차이점을 비교할 때     

`$git diff  `  
git add하기 전과 add한 후의 파일 내용을 비교할 때  

`$git reset --hard "버전 id"   `  
아래 명령은 버전 id로 돌아가는 명령입니다.  
   
`$git revert "버전 id"  `  
버전 id의 커밋을 취소한 내용을 새로운 버전으로 만드는 명령   
 
# 브랜치  
`$git branch  `  
브랜치의 목록을 볼 때  
`$git branch "새로운 브랜치 이름"  `  
브랜치를 생성할 때   
`$git branch -d  `  
브랜치를 삭제할 때  
`$git branch -D  `  
병합하지 않은 브랜치를 강제 삭제할 때   
`$git checkout "전환하려는 브랜치 이름" `     
브랜치를 전환(체크아웃)할 때  
`$git checkout -b "생성하고 전환할 브랜치 이름"  `  
브랜치를 생성하고 전환까지 할 때   
`$git log "비교할 브랜치 명 1".."비교할 브랜치 명 2"  `  
브랜치 간에 비교할 때  
`$git diff "비교할 브랜치 명 1".."비교할 브랜치 명 2"`  
브랜치 간의 코드를 비교 할 때     
`$git log --branches --graph --decorate --oneline `   
로그에 모든 브랜치를 표시하고, 그래프로 표현하고, 브랜치 명을 표시하고, 한줄로 표시할 때    
`$git log --branches --decorate --graph --oneline`  
git log 확인하기      

git log master..exp    
git log exp..master       
git log -p exp..master    

 ## 브랜치 병합  
`$git checkout A  `  
$git merge B -> 중요한 점! 꼭 A로 이동해서 B를 MERGE  

# GIT 원격 저장소 ( GIT HUB )  
`$git clone https://github.com/hanyujin/git-project.git `    
git소스코드를 지역 저장소로 가져옴   

`git remote add origin https://github.com/hanyujin/20dollerBill.git`  
`git remote add friend https://github.com/hanyujin/20dollerBill.git`  
`git remote remove friend`    
origin : 기본 원격 저장소   


`$ git remote -v`  
origin	https://github.com/hanyujin/20dollerBill.git (fetch)  
origin	https://github.com/hanyujin/20dollerBill.git (push)  


`$git log  `  
`$git log --reverse `  
거꾸로 출력함  

`$ git push -u origin master`    
로컬 저장소를 원격저장소로 보낼 때   
  

sha1 방법으로 hash 를 통과시켜 object파일안에 만들고 index에 object정보를 담고있다...  
