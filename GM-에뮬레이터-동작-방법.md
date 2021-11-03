OS 환경
- ubuntu 18.04

원격 레포에서 클론 진행  
`git clone https://github.com/gpu-is-mine/gpu-manager.git`

apt 모듈 업데이트  
`sudo apt update`

 pip 다운로드  
`sudo apt install python3-pip`

pip 업데이트  
`pip3 install --upgrade pip`

python 코드에서 사용되는 도커 도구 다운로드  
`pip3 install docker`

도커 설치  
`sudo apt-get update && \
sudo apt-get install -y apt-transport-https ca-certificates curl software-properties-common && \
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - && \
sudo apt-key fingerprint 0EBFCD88 && \
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" && \
sudo apt-get update && \
sudo apt-get install -y docker-ce && \
sudo usermod -aG docker ubuntu && \
sudo curl -L "https://github.com/docker/compose/releases/download/1.23.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose && \
sudo chmod +x /usr/local/bin/docker-compose && \
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose`

도커 데몬 실행 위해 EC2 재연결  

클론한 폴더 이동  
`cd gpu-is-mine`

권한 변경  
`chmod 755 auto-script-gm.sh`

gpu manager 실행  
`/bin/sh auto-script-gm.sh`
