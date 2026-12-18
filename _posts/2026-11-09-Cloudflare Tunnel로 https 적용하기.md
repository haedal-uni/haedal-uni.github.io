---
categories: Project Overwatch
tags: [Cloudflare, Docker]
---

# Cloudflare Tunnel로 https 적용하기

Linux 서버에서 Docker로 배포하고 있던 서비스에 https를 붙였다.

가비아에서 도메인을 사고 Cloudflare Tunnel을 썼다.

돈이 든 건 도메인값뿐이고 Cloudflare 계정과 터널, 인증서는 전부 무료다.

<br><br><br><br>

## 1. https 적용 이유

`http://서버 ip주소:포트번호`로 서비스하는 동안 브라우저가 막아 버리는 기능이 있었다.

- 결과 카드를 휴대폰 공유창으로 보내는 "공유하기"
- 음성 입력
- 홈 화면에 앱처럼 추가(PWA)

셋 다 https에서만 허용하는 기능이라 http로는 동작하지 않는다.

<br><br><br><br>

## 2. Caddy 대신 Cloudflare Tunnel

https를 붙이는 방법으로 Caddy와 Cloudflare Tunnel을 비교했다.

Caddy는 인증서를 알아서 받아 주는 웹 서버라서 https 붙이기에 편하다.

문제는 인증서를 받을 때 "이 도메인이 내 것"이라는 걸 증명해야 한다는 점이다.

보통은 서버의 80번이나 443번 포트로 증명하는데, 내가 쓰는 서버는 여러 사람이 같이 쓰는 공유 서버라 그 포트를 쓸 수 없다.

포트 말고 DNS로 증명하는 방법도 있지만, Caddy에는 가비아 DNS를 지원하는 기능이 없었다.

그래서 Cloudflare Tunnel로 정했다.

<br>

"도메인을 서버 IP에 연결하고 쓰던 포트로 접속하면 되는 거 아닌가?" 하는 생각도 했다.

그렇게 하면 `http://도메인:포트번호`까지는 된다.

하지만 여전히 http라서 위에서 말한 기능은 안 된다.

https에는 인증서가 필요하고, 쓰던 포트만으로는 인증서를 받을 수 없다.

<br>

Cloudflare Tunnel은 방식이 다르다.

인증서는 Cloudflare가 갖고 있고, 내 서버에서 `cloudflared`라는 작은 프로그램이 Cloudflare 쪽으로 먼저 연결을 건다.

사용자가 도메인으로 들어오면 Cloudflare가 그 연결을 타고 내 서버의 기존 포트로 넘겨 준다.

그래서 새로 열 포트가 없고, 돌고 있던 서비스는 그대로 둔 채 https만 붙는다.

가비아 도메인도 네임서버만 Cloudflare로 바꾸면 된다.

<br><br><br><br>

## 3. 가비아 도메인을 Cloudflare에 연결

가비아에서 도메인을 먼저 산다.

구매 화면의 네임서버는 "가비아 네임서버 사용" 그대로 둔다.

Cloudflare 네임서버는 아직 모르니 나중에 바꾼다.

<br>

Cloudflare에 로그인해서 `Add a domain`을 누르고 산 도메인을 입력한다.

요금제는 `Free`를 고른다.

이때 화면 아래에서 `Add record`가 아니라 `Continue`를 누르면 된다.

<img src="/assets/img/posts/ac7ca6a1-5bb2-46ab-b033-65aa809f8111.png" width="70%"/>

<br><br>

그러면 네임서버 두 개를 알려 준다. (ex. `xx.ns.cloudflare.com`)

Cloudflare nameservers에 적힌 이 두 개를 복사해 둔다.

<img src="/assets/img/posts/31ea89da-a424-4190-a727-aac2c802651b.png" width="70%"/>

<br><br>

다시 가비아로 가서 My가비아 → 도메인 관리 → 해당 도메인의 네임서버 설정으로 들어간다.

1차, 2차 칸에 복사한 두 개를 붙이고 저장한다.

원래 있던 네임서버는 지운다.

<br>

Cloudflare에서 도메인 상태가 `Active`로 바뀌면 연결이 끝난 것이다.

몇 분에서 몇 시간, 길면 하루까지 걸린다고 한다.

완료되면 메일도 온다.

<br><br><br><br>

## 4. 터널 만들기

Cloudflare 대시보드에서 Zero Trust로 들어간다.

처음이면 팀 이름을 정하라고 하는데 아무 이름이나 넣고, 요금제는 Free를 고른다.

이때 결제 정보 입력 창이 나온다.

<br>

Networks → Tunnels → `Create a tunnel`을 누르고 터널 종류는 `Cloudflared`로 한다.

이름을 정하면 설치 안내 화면이 나오는데, 운영 체제는 `Docker`를 체크한다.

화면에 나온 명령어에서 `--token` 뒤에 붙은 긴 문자열을 복사해 둔다.

이 토큰은 비밀번호처럼 다뤄야 한다.

<br><br><br><br>

## 5. 서버에서 터널 켜기

서버 터미널에서 아래 명령어를 한 번 실행한다.

`<token 입력>` 자리에는 방금 복사한 문자열을 넣는다.

```bash
docker run -d --name overwatch-tunnel --restart unless-stopped --network host \
  cloudflare/cloudflared:latest tunnel --no-autoupdate run --token <token 입력>
```

<br>

`--network host`는 이 컨테이너가 서버의 `localhost:포트번호`로 바로 접근하게 하는 옵션이다. 기존에 돌던 Django도 이 주소로 접근한다.

`--restart unless-stopped`는 서버가 재부팅돼도 알아서 다시 켜 주는 옵션이다.

기존 컨테이너는 건드리거나 다시 띄울 필요가 없다.

새 포트도 열지 않으니 다른 사람 서비스와 겹칠 일도 없다.

<br>

Cloudflare 터널 화면에서 상태가 `HEALTHY`로 바뀌면 연결된 것이다.

안 바뀌면 서버에서 `docker logs overwatch-tunnel`로 로그를 본다.

<br><br><br><br>

## 6. 도메인 연결 (Route 추가)

만든 터널에 들어가서 `Add a route`를 누르고 아래처럼 작성한다.

화면에 따라 메뉴 이름이 `Public Hostname` 또는 `Published application routes`로 나온다.

<img src="/assets/img/posts/a018adf3-cff1-46ac-b620-21bccaf95e7a.png" width="60%" />

<br><br> 

- Subdomain : 비워 두면 주소가 구매한 도메인 그대로 된다. `coach`를 넣으면 `coach.구매한 도메인`이 된다.
- Domain : 구매한 도메인
- Service Type : `HTTP`
- URL : `localhost:docker포트번호`

URL의 포트는 Docker로 서비스를 띄울 때 서버 쪽에 열어 둔 포트를 쓴다.

예를 들어 `docker ps`의 PORTS가 `0.0.0.0:8080->8000/tcp`라면 서버의 8080 포트로 들어온 요청이 컨테이너 안의 Django 8000번 포트로 전달된다.

이 경우 URL에는 앞쪽의 서버 포트를 넣어 `localhost:8080`으로 적는다.

<br><br><br><br>

## 7. Django 설정 바꾸기

여기까지 하면 https로 접속은 되지만 그대로 두면 채팅 전송이 막힌다.

`settings.py`를 아래처럼 바꿔야 한다.

```python
ALLOWED_HOSTS = ['구매한 도메인', '서버 ip주소', 'localhost', '127.0.0.1']

# 없으면 https 주소에서 채팅 전송이 403(CSRF 실패)으로 막힌다
CSRF_TRUSTED_ORIGINS = ['https://구매한 도메인']

# Cloudflare가 https로 받았다는 표시를 믿는다
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
```

<br>

`ALLOWED_HOSTS`는 Django가 받아 줄 주소 목록이다.

새 도메인을 넣지 않으면 Django가 그 주소로 온 요청을 거절한다.

`CSRF_TRUSTED_ORIGINS`는 https 주소에서 보낸 요청을 CSRF 검사에서 믿어 주는 목록이다. 없으면 채팅 전송이 403으로 막힌다.

`SECURE_PROXY_SSL_HEADER`는 사용자가 https로 들어오지만 Cloudflare에서 내 서버까지는 http로 오기 때문에, Django는 원래 https였는지 알 수 없다.

그래서 Cloudflare가 붙여 주는 "원래 https였다"는 표시를 믿도록 설정한다.

<br>

Subdomain에 `coach`를 넣었다면 `ALLOWED_HOSTS`와 `CSRF_TRUSTED_ORIGINS` 두 곳 모두 `coach.구매한 도메인`으로 써야 한다.

바꾼 파일을 평소처럼 서버에 복사하고 컨테이너를 다시 시작한다.

<br><br><br><br>

## 8. 확인

`https://구매한 도메인`으로 접속해서 주소창에 자물쇠가 보이는지 본다.

채팅을 하나 보내서 답이 오는지도 본다. 403이 나면 `CSRF_TRUSTED_ORIGINS` 철자부터 확인한다.

휴대폰으로 스탯창을 분석해서 결과 카드에 "공유하기" 버튼이 뜨는지, `/game/` 같은 다른 경로가 열리는지도 같이 본다.

<br><br><br><br>

## 9. 참고

인증서 갱신은 Cloudflare가 알아서 하니 따로 할 일은 없다.

브라우저 localStorage에 쌓이는 기록(내 기록 같은 것)은 주소별로 따로 저장된다.

그래서 예전 `http://서버 ip주소:포트번호`에서 쌓은 기록은 새 https 주소에서 보이지 않는다.

<br>

도메인을 사기 전에 먼저 시험해 보고 싶으면 아래 명령어를 쓰면 된다.

```bash
docker run --rm --network host cloudflare/cloudflared:latest tunnel --url http://localhost:포트번호
```

로그에 찍히는 `https://무작위단어.trycloudflare.com` 주소로 열린다.

켤 때마다 주소가 바뀌는 시험용이고, 채팅 전송까지 해 보려면 그 주소를 7번 settings에 넣어야 한다.

<br>

되돌리고 싶으면 서버에서 컨테이너를 지우고, Cloudflare 터널 화면에서 터널도 지운다.

```bash
docker rm -f overwatch-tunnel
```

settings에 추가한 세 줄은 남겨 둬도 기존 http 접속에는 영향이 없다.
