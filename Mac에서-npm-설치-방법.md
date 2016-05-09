1. 일단 이미 설치된 node와 npm을 제거한다.
brew uninstall node

만약 패키지를 다운 받아 직접 설치 하였다면 /usr/local/bin, /usr/local/include, usr/local/lib/node_modules 등(더 있는 것 같은데 뭐였는지... 여튼 샅샅이 뒤져서 지운다.)을 모두 삭제하여 node와 npm을 모두모두 지워준다.

2. brew를 설치한다.(알아서)

3. npm 없이 node를 설치한다.
brew install node --without-npm

4. 계정 폴더에서 .bash_profile로 PATH 만들어 준다.
cd
vi .bash_profile
export PATH가 보이면 그 옆에다 적어준다.
export PATH = "/usr/local/Cellar/node/6.1.0/bin:$PATH"
(6.1.0은 node버전에 따라 달라질 수 있다. 확인은 node -v)
실행한다.
source .bash_profile

5. npm을 설치한다.
curl -L https://www.npmjs.com/install.sh | sh

6. 확인
npm -v

7. grunt client 설치
sudo npm install -g grunt-cli

8. npm 시행
먼저 서버에 올릴 폴더를 찾아간다.(angularJs-1.5.5, project-web 등)
본인은 git에 clone된 project-web 폴더에 들어감.
폴더 안에 package.json이 있으면 거기서 명령어 실행
grunt server

그럼 아름다운 웹페이지가 뜸.(만세~>_<)