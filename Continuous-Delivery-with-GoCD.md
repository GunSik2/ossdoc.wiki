
## 설치 
Ubuntu 서버에 설치
1. Download 
  ```bash
  sudo apt-get update
  sudo apt-get install default-jdk // Open jdk 설치 시
  sudo apt-get install oracle-java8-installer // Oracle jdk 설치 시
  wget http://download.go.cd/gocd-deb/go-server-14.4.0-1356.deb
  wget http://download.go.cd/gocd-deb/go-agent-14.4.0-1356.deb
  sudo dpkg -i go-server-14.4.0-1356.deb
  sudo dpkg -i go-agent-14.4.0-1356.deb
  ```
1. 프로세스 시작/중지
  ```bash
  sudo service go-server start
  sudo service go-agent start
  sudo service go-server stop  
  sudo service go-agent stop
  ``` 
1. 서버 접속
  웹브라우저로 접속 : http://host:8153/go
1. 
  
## 참조 사이트
* Go 홈페이지 
* http://estsauver.com/continuous-delivery-with-go/
* https://diarmuidmoloney.wordpress.com/2011/11/24/thoughtworks-go/