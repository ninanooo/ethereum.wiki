2018-08-02
### 리눅스 설치
1. VirtualBox 설치 (5.2.16)
2. Ubuntu 설치 (Ubuntu 18.04.1 LTS)

### Ethereum 설치 (https://github.com/ethereum/go-ethereum 참조)
1. Github에서 소스 파일 받기
 * sudo apt-get install git
 * git clone https://github.com/ethereum/go-ethereum
2. geth 빌드
 * sudo apt-get install -y build-essential libgmp3-dev golang
 * cd go-ethereum
 * make geth
3. geth 경로 설정
 * .bashrc에 PATH=$PATH:$HOME/go-ethereum/build/bin 추가

### Ethereum 실행
1. genesis 블록 생성
 * genesis.json 파일 작성
 * 
2. geth 실행
 * 
3. console 실행
 * geth attach eth-data/geth.ipc

### Mist 브라우저 설치
1. 다운로드 주소: https://github.com/ethereum/mist/releases
 * Ethereum Wallet and Mist Beta 0.11.1
 * Ethereum-Wallet-linux64-0-11-1.deb (2018.08.08 기준) --> 더블클릭 --> 설치
2. 실행
 * ethereumwallet --rpc /home/dhkimlabtop/eth-data/geth.ipc
