인증서 발급 (certbot).
 CSP에 IDP로 접속을 하기 위해서는 공인된 DOMAIN이 필요하다.
 자체인증서를 사용하는 경우에는 MC-IAM-MANAGER를 통한 CSP 제어가 불가능하다.
 

### 필수 조건
- 외부 접근이 가능한 Ubuntu (22.04 테스트 완료) (포트 오픈 : https-443, http-80, ssh-ANY)
- docker(24+) 및 docker-compose(v2)
- 도메인 이름 (예: megazone.com)
- SSL을 등록하기 위한 이메일 주소


### 1단계 : 소스 복사

```bash
git clone <https://github.com/m-cmp/mc-iam-manager> <YourFolderName>
```

### 2단계 : 환경 설정
  .env_sample 파일을 참조하여 .env 생성 및 파일에 설정값을 반영

  ```bash
  cp .env_sample .env
  ```

#### 환경 변수 편집
  ```bash
  nano .env
  ```

  주요 설정 항목:
  - `DOMAIN_NAME`: 도메인 이름 (예: mciam.megazone.com)
  - `EMAIL`: SSL 인증서 발급용 이메일
  - `MC-IAM-MANAGER_PORT`: 애플리케이션 포트 (기본값: 3000)
  - `MC-IAM-MANAGER-KEYCLOAK_ADMIN`: Keycloak 관리자 계정
  - `MC-IAM-MANAGER-KEYCLOAK_ADMIN_PASSWORD`: Keycloak 관리자 비밀번호

#### SSL 인증서 발급(필요시)
  # SSL 인증서 발급  
  ```bash  
  sudo docker compose -f docker-compose.cert.yaml up
  ```

  ** 인증서 갱신 : Let's Encrypt 인증서는 90일마다 갱신이 필요합니다.
  ```bash

  # 수동 갱신
  sudo docker compose -f docker-compose.cert.yaml run --rm mcmp-certbot renew

  # 자동 갱신 설정 (cron)
  0 12 * * * /usr/bin/docker compose -f /path/to/docker-compose.cert.yaml run --rm mcmp-certbot renew
  ```

  성공적인 인증서 발급 시 다음과 같은 메시지가 표시됩니다:
  ```
  mcmp-certbot  | Requesting a certificate for [도메인 이름]
  mcmp-certbot  | Successfully received certificate.
  mcmp-certbot  | Certificate is saved at: /etc/letsencrypt/live/[도메인 이름]/fullchain.pem
  mcmp-certbot  | Key is saved at: /etc/letsencrypt/live/[도메인 이름]/privkey.pem
  mcmp-certbot  | This certificate expires on 2025-10-20.
  ```

#### Nginx 설정 생성
  환경 변수를 기반으로 Nginx 설정 파일을 생성합니다.
  # Nginx 설정 스크립트 실행( nginx.template.conf 를 이용하여 nginx.conf 파일 생성 )
  ```bash
  ./asset/setup/0_preset_prod.sh
  ```

  생성된 파일: `dockerfiles/nginx/nginx.conf`
  ** keycloak 주소는 /auth를 붙임. **
  ```bash
   location /auth/ {
            proxy_pass http://mciam-keycloak:8080/auth/;
  ```



## MC-ADMIN-CLI 를 이용하는 경우 MCC command 를 통해 설치가 가능하다.

