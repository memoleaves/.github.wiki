# Front-End 환경구축

## 0. Ubuntu 22.04

## 1.  `node.js` 다운로드

전역 설치할 `yarn`과 `vite`를 위해 `node.js`의 설치가 필요하다.
특히 `vite`는 `14.18`또는 `16`이상의 버전을 요구하기 때문에, 우분투 패키지 저장소가 아닌 `curl`을 이용해 다운 받아야 한다. 

```bash
cd ~
sudo apt-get install -y curl
curl -sL https://deb.nodesource.com/setup_18.x -o nodesource_setup.sh
sudo bash nodesource_setup.sh
sudo apt-get install -y nodejs
```

> (주의)우분투 패키지 매니저를 사용하여 `nodejs`를 설치할 경우 설치되는`12.x`버전에서 이미 `yarn`등을 전역으로 설치하면 에러가 발생할 수 있음

```bash
node --version			//18.16.0
```

## 2. `npm` 업데이트

```bash
sudo npm install -g npm@9.6.7
```

## 3. `yarn` 설치

```bash
npm install -g yarn
```

버전 확인

```bash
yarn --version			//1.22.19
```



## 3. 프로젝트 실행

```bash
mkdir memoleaf
cd memoleaf
git pull https://github.com/memoleaves/frontend
cd frontend

yarn
yarn dev
```



# 기능구현

## 1. 홈페이지

## 2. 회원가입/로그인