2018-08-02
## 리눅스 설치
1. VirtualBox 설치 (5.2.16)
2. Ubuntu 설치 (Ubuntu 18.04.1 LTS)
## Ethereum 설치 (https://github.com/ethereum/go-ethereum <-- 최신사이트인지 확인 필요)
1. Github에서 소스 파일 받기
 * sudo apt-get install git
 * git clone https://github.com/ethereum/go-ethereum
2. geth 빌드
 * sudo apt-get install -y build-essential libgmp3-dev golang
 * cd go-ethereum
 * make geth
3. geth 경로 설정
 * .bashrc에 PATH=$PATH:$HOME/go-ethereum/build/bin 추가