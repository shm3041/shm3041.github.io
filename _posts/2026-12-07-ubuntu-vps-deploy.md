---
layout: post
tags: [Ubuntu, Nginx, systemd, HTTPS, GitHubActions, 배포]
title: Ubuntu VPS에 웹 서비스 올리기 — 첫 접속부터 HTTPS 배포 자동화까지
date: 2026-12-07 19:00:00 +0900
categories: 서버
description: VPS를 막 산 상태에서 SSH 키 접속, 작업 계정, SSH 잠그기, UFW 방화벽, 도메인 연결, systemd로 앱 상시 실행, Nginx reverse proxy, Let's Encrypt HTTPS, GitHub Actions 배포까지. 각 단계를 어디서, 어떤 계정으로, 무엇을, 왜 하는지 함께 정리했습니다.
---

VPS(Virtual Private Server)를 처음 사면 콘솔에 IP 주소와 root 계정 하나만 덩그러니 주어집니다. 여기에 코드를 올려 `node server.js`만 실행해도 화면은 뜨지만, SSH 창을 닫으면 서비스가 꺼지고, 비밀번호 로그인을 노리는 봇이 몇 분 만에 몰려오고, 주소창에는 "주의 요함"이 뜹니다. 이 글은 그 사이를 메우는 과정, 즉 빈 Ubuntu 서버를 받은 순간부터 도메인과 HTTPS가 붙은 서비스를 `git push` 한 번으로 배포하는 상태까지를 순서대로 정리한 것입니다.

예시는 Ubuntu 24.04 LTS 서버에 Node.js 앱 하나를 올리는 상황입니다. 앱이 Spring Boot나 FastAPI여도 7장(앱 실행 환경)만 바뀌고 나머지는 그대로 적용됩니다. 글에 나오는 IP `203.0.113.10`과 도메인 `example.com`은 문서용 예시 값이므로 본인 값으로 바꿔 읽으면 됩니다.

## 1. 전체 그림과 작업 순서

완성된 구조부터 보겠습니다. 사용자의 요청은 DNS로 서버 IP를 찾은 뒤 방화벽을 지나 Nginx에 도착하고, Nginx가 같은 서버 안에서만 열려 있는 앱(127.0.0.1:3000)으로 넘겨 줍니다. 앱은 인터넷에 직접 노출되지 않습니다.

```mermaid
flowchart TB
    U["사용자 브라우저"] -->|"① example.com 조회"| D["DNS (A 레코드)"]
    D -->|"② 203.0.113.10"| U
    U -->|"③ HTTPS 443"| F
    G["GitHub Actions"] -.->|"⑤ SSH 22"| F
    subgraph S["Ubuntu VPS (203.0.113.10)"]
        F["UFW 방화벽<br/>22·80·443만 허용"]
        F --> N["Nginx :443<br/>TLS 종료 · reverse proxy"]
        F -.-> SS["sshd :22"]
        N -->|"④ http://127.0.0.1:3000"| A["Node.js 앱<br/>(systemd가 관리)"]
        SS -.->|"deploy.sh"| A
        A --> DB[("DB<br/>127.0.0.1:5432")]
    end
```

실선은 사용자 요청이 지나가는 길이고, 점선은 배포가 지나가는 길입니다.

작업은 아래 순서로 진행합니다. 순서에 이유가 있습니다. 방화벽을 켜기 전에 SSH를 허용하지 않으면 서버에서 쫓겨나고, 도메인을 연결하기 전에 HTTPS 인증서를 받으려 하면 발급이 실패합니다.

| 순서 | 단계 | 어디서 | 어떤 계정으로 | 무엇을 | 왜 |
|---|---|---|---|---|---|
| 1 | VPS 생성 | 업체 콘솔, 로컬 PC | 내 PC 사용자 | SSH 키 만들고 서버 생성 | 비밀번호 대신 키로 접속하기 위해 |
| 2 | 기본 세팅 | 서버 | root | 업데이트, 시간대, 작업 계정, swap | 이후 작업의 바탕 |
| 3 | SSH 잠그기 | 서버 | deploy (sudo) | root·비밀번호 로그인 차단, fail2ban | 무차별 대입 공격 차단 |
| 4 | 방화벽 | 서버 | deploy (sudo) | UFW로 22·80·443만 허용 | 의도하지 않은 포트 노출 방지 |
| 5 | 도메인 연결 | 도메인 업체 콘솔 | - | A 레코드 등록 | HTTPS 발급의 전제 조건 |
| 6 | 앱 설치 | 서버 | deploy | 런타임 설치, 코드 clone, 환경 변수 | 서비스 실행 준비 |
| 7 | 상시 실행 | 서버 | deploy (sudo) | systemd service 등록 | 로그아웃·장애·재부팅 후에도 실행 |
| 8 | 웹 서버 | 서버 | deploy (sudo) | Nginx reverse proxy | 앱 앞단에서 요청을 받아 넘김 |
| 9 | HTTPS | 서버 | deploy (sudo) | Certbot으로 인증서 발급·자동 갱신 | 암호화, 브라우저 경고 제거 |
| 10 | 배포 자동화 | GitHub, 서버 | GitHub Actions → deploy | push하면 서버가 새 코드로 재시작 | 수동 배포 실수 제거 |

글의 명령은 실행 위치가 섞여 있어서, 코드 블록 첫 줄 주석으로 어디서 실행하는지 적었습니다.

| 표기 | 실행 위치 |
|---|---|
| `# [로컬]` | 내 PC의 터미널(Windows는 PowerShell, macOS는 터미널) |
| `# [서버 root]` | 서버에 root로 접속한 상태 |
| `# [서버 deploy]` | 서버에 작업 계정 deploy로 접속한 상태. 관리자 명령은 앞에 `sudo` |

## 2. VPS 고르기와 서버 만들기

### 2.1 무엇을 고르나

업체(AWS Lightsail, Vultr, DigitalOcean, 국내 클라우드 등)마다 화면은 달라도 고르는 항목은 거의 같습니다.

| 항목 | 권장 | 이유 |
|---|---|---|
| OS | Ubuntu 24.04 LTS | LTS는 표준 보안 업데이트를 5년 동안 받습니다(24.04는 2029년 5월까지). 자료가 가장 많습니다 |
| 리전 | 사용자와 가까운 곳(국내 서비스면 서울) | 왕복 지연 시간(latency)이 줄어듭니다 |
| 인증 방식 | SSH 키 | 비밀번호는 추측·대입 공격 대상이 됩니다 |
| 백업 | 스냅샷 기능 켜기 | 설정을 망가뜨려도 통째로 되돌릴 수 있습니다 |

사양은 무엇을 올리느냐에 따라 다릅니다. 아래는 제가 기준으로 삼는 값이고, 실제로는 작게 시작해서 `free -h`로 메모리 사용량을 보고 올리는 편이 돈이 덜 듭니다.

| 용도 | vCPU | RAM | 디스크 |
|---|---|---|---|
| 정적 사이트, 작은 Node·Python API | 1 | 1GB (+ swap 2GB) | 25GB |
| Node·Python 앱 + PostgreSQL 같은 서버 | 2 | 2~4GB | 50GB |
| Spring Boot(JVM) + DB | 2 | 4GB 이상 | 50GB |

### 2.2 SSH 키 만들기

서버를 만들기 전에 내 PC에서 키 쌍을 만듭니다. 비밀 키(`id_ed25519`)는 내 PC에만 두고, 공개 키(`id_ed25519.pub`)만 서버에 등록합니다. 서버는 공개 키로 "이 사람이 비밀 키를 가지고 있는지"만 확인하므로 비밀 키가 네트워크로 나가는 일은 없습니다. Windows 10 이후에는 OpenSSH 클라이언트가 기본으로 들어 있어 PowerShell에서 그대로 실행됩니다.

```bash
# [로컬]
ssh-keygen -t ed25519 -C "my-laptop"
# 저장 위치는 Enter(기본값), passphrase는 비밀 키 파일을 잠그는 암호라 설정을 권장
cat ~/.ssh/id_ed25519.pub        # Windows PowerShell: type $HOME\.ssh\id_ed25519.pub
```

`ed25519`는 RSA보다 키가 짧고 빠르며 현재 OpenSSH가 권장하는 방식입니다. 출력된 `ssh-ed25519 AAAA... my-laptop` 한 줄을 업체 콘솔의 SSH 키 등록 칸에 붙여 넣고 서버를 생성합니다.

### 2.3 첫 접속

```bash
# [로컬]
ssh root@203.0.113.10
```

처음 접속하면 `The authenticity of host ... can't be established`와 함께 서버의 fingerprint가 나옵니다. 업체 콘솔에 fingerprint가 표시되면 같은지 확인하고 `yes`를 입력합니다. 이 값은 `~/.ssh/known_hosts`에 저장되고, 다음부터 서버가 바뀌면(혹은 누가 중간에서 가로채면) 경고가 뜹니다. 업체에 따라 기본 계정이 root가 아니라 `ubuntu`인 경우도 있으니 콘솔에 적힌 계정 이름을 씁니다.

## 3. 첫 접속 후 기본 세팅

### 3.1 패키지 업데이트

```bash
# [서버 root]
apt update            # 패키지 목록(어떤 버전이 있는지)을 새로 받음
apt upgrade -y        # 설치된 패키지를 실제로 최신 버전으로 올림
ls /var/run/reboot-required 2>/dev/null && reboot   # 커널 등이 바뀌어 재부팅이 필요하면 재부팅
```

`update`는 목록만 갱신하고 아무것도 설치하지 않습니다. 실제 설치는 `upgrade`가 합니다. 서버 이미지는 만들어진 지 몇 달 지난 경우가 많아서 첫 업그레이드에서 보안 패치가 수십 개씩 올라오는 것이 보통입니다.

### 3.2 시간대와 hostname

```bash
# [서버 root]
timedatectl set-timezone Asia/Seoul
hostnamectl set-hostname web-1
timedatectl            # Time zone: Asia/Seoul (KST, +0900) 확인
```

시간대를 바꾸는 이유는 로그 때문입니다. 장애가 났을 때 "오후 3시에 에러가 났다"는 제보와 UTC로 찍힌 로그를 맞춰 보려면 매번 9시간을 계산해야 합니다. hostname은 서버가 여러 대가 됐을 때 터미널 프롬프트로 어느 서버에 접속했는지 구분하는 용도입니다.

### 3.3 작업 계정 만들기

root는 모든 권한을 가진 계정이라 오타 하나(`rm -rf / tmp`처럼 공백 하나 잘못 들어간 명령)가 그대로 서버 전체에 적용됩니다. 그래서 평소에는 일반 계정으로 작업하고 관리자 권한이 필요한 명령에만 `sudo`를 붙입니다. `sudo`를 쓰면 누가 언제 어떤 관리자 명령을 실행했는지 `/var/log/auth.log`에 남는 것도 장점입니다.

```bash
# [서버 root]
adduser deploy                       # 비밀번호는 sudo 실행 때 쓰므로 길게 설정
usermod -aG sudo deploy              # sudo 그룹에 추가 = 관리자 명령 사용 가능
rsync --archive --chown=deploy:deploy ~/.ssh /home/deploy   # root에 등록된 공개 키를 deploy에게 복사
```

마지막 줄은 서버 생성 때 등록한 공개 키(`/root/.ssh/authorized_keys`)를 deploy 계정에도 복사해서, 같은 키로 deploy에 접속할 수 있게 합니다. `--chown`을 빠뜨리면 파일 소유자가 root로 남아 SSH가 키를 거부합니다.

**지금 연결된 root 창은 닫지 말고**, 로컬에서 새 터미널을 열어 deploy 접속을 확인합니다. 설정이 잘못됐을 때 되돌릴 통로를 남겨 두는 습관입니다.

```bash
# [로컬] 새 터미널에서
ssh deploy@203.0.113.10
sudo whoami          # deploy 비밀번호 입력 후 root가 출력되면 성공
```

### 3.4 swap 만들기 (RAM 2GB 이하일 때)

swap은 RAM이 부족할 때 디스크 일부를 메모리처럼 쓰는 공간입니다. 디스크는 RAM보다 훨씬 느리므로 평소 성능을 올려 주지는 않습니다. 대신 `npm ci`나 빌드처럼 잠깐 메모리를 많이 쓰는 작업에서 리눅스의 OOM killer가 프로세스를 강제로 종료하는 일을 막아 줍니다. RAM 1GB 서버에서 빌드가 `Killed` 한 줄만 남기고 죽는다면 거의 이 문제입니다.

```bash
# [서버 deploy]
sudo fallocate -l 2G /swapfile       # 2GB 파일 생성
sudo chmod 600 /swapfile             # root만 읽게 함 (메모리 내용이 기록되므로)
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab   # 재부팅 후에도 자동으로 켜짐
free -h                              # Swap: 2.0Gi 확인
```

### 3.5 보안 업데이트 자동 설치

Ubuntu 서버에는 `unattended-upgrades`가 기본으로 들어 있어 보안 업데이트를 매일 자동으로 설치합니다. 켜져 있는지만 확인합니다.

```bash
# [서버 deploy]
cat /etc/apt/apt.conf.d/20auto-upgrades
# APT::Periodic::Update-Package-Lists "1";
# APT::Periodic::Unattended-Upgrade "1";      ← 두 줄 모두 "1"이면 켜진 상태
sudo dpkg-reconfigure --priority=low unattended-upgrades   # 꺼져 있으면 이 명령으로 켬
```

## 4. SSH 잠그기

### 4.1 왜 필요한가

공인 IP를 가진 서버는 만들자마자 전 세계 봇의 스캔 대상이 됩니다. 서버를 만들고 하루만 지나도 실패한 로그인 기록이 쌓여 있는 것을 직접 볼 수 있습니다.

```bash
# [서버 deploy]
sudo grep -c "Invalid user" /var/log/auth.log         # 없는 계정으로 시도한 횟수
sudo grep "Invalid user" /var/log/auth.log | tail -5  # admin, test, oracle 같은 흔한 이름들
```

키 인증만 허용하면 이런 대입 공격은 원리적으로 통하지 않습니다. 비밀번호는 맞힐 수 있지만 ed25519 비밀 키는 맞힐 수 없기 때문입니다.

### 4.2 root 로그인과 비밀번호 로그인 끄기

설정은 `/etc/ssh/sshd_config`를 직접 고치지 말고 `/etc/ssh/sshd_config.d/` 아래에 파일을 따로 만들어 넣습니다. 패키지 업데이트가 원본 파일을 바꿔도 내 설정이 덮이지 않고, 무엇을 바꿨는지 한 파일로 보입니다.

여기서 파일 이름이 중요합니다. sshd는 같은 설정이 여러 번 나오면 **처음 읽은 값**을 쓰고, 이 폴더의 파일은 이름 순서(사전순)로 읽습니다. 일부 클라우드 이미지에는 `50-cloud-init.conf`에 `PasswordAuthentication yes`가 들어 있어서, 내 파일 이름이 그보다 뒤(예: `99-hardening.conf`)면 비밀번호 로그인이 꺼지지 않습니다. 그래서 `00-`으로 시작하게 만듭니다.

```bash
# [서버 deploy]
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf > /dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
EOF

sudo sshd -t                     # 문법 검사. 아무것도 출력되지 않으면 정상
sudo systemctl reload ssh        # 접속 중인 세션은 끊지 않고 설정만 다시 읽음
sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication|kbdinteractive'
# permitrootlogin no / passwordauthentication no / kbdinteractiveauthentication no
```

마지막 `sshd -T`는 모든 설정 파일을 합친 **최종 적용 값**을 보여 줍니다. 파일에 써 넣은 값이 아니라 이 출력이 실제로 적용된 값이므로, 앞의 파일 순서 문제가 있으면 여기서 드러납니다.

| 설정 | 의미 | 바꾸는 이유 |
|---|---|---|
| `PermitRootLogin no` | root로 직접 SSH 로그인 금지 | 공격자가 계정 이름(root)을 이미 알고 있는 상태를 없앰 |
| `PasswordAuthentication no` | 비밀번호 로그인 금지 | 대입 공격 차단 |
| `KbdInteractiveAuthentication no` | 키보드 입력 방식 인증 금지 | 이것이 켜져 있으면 비밀번호를 다른 경로로 물어볼 수 있음 |
| `PubkeyAuthentication yes` | 공개 키 인증 허용 | 기본값이지만 의도를 명시 |

로컬에서 확인합니다. 아래 두 결과가 나오면 성공입니다.

```bash
# [로컬]
ssh root@203.0.113.10       # root@203.0.113.10: Permission denied (publickey).
ssh deploy@203.0.113.10     # 정상 접속
```

### 4.3 SSH 포트를 바꿔야 하나

22번 포트를 2222 같은 번호로 바꾸면 로그의 스캔 기록은 줄어듭니다. 하지만 키 인증만 허용한 상태에서는 보안이 크게 달라지지 않고, 방화벽·업체 보안 그룹·접속 명령(`ssh -p`)을 모두 함께 바꿔야 해서 실수 여지가 늘어납니다. 또 Ubuntu 24.04의 SSH는 systemd socket activation(`ssh.socket`)으로 동작해서, 포트 설정이 예전 방식과 다르게 적용됩니다. 이 글에서는 22번을 그대로 두고 fail2ban으로 반복 시도를 막습니다.

### 4.4 fail2ban

fail2ban은 로그를 지켜보다가 일정 시간 안에 로그인 실패를 여러 번 한 IP를 방화벽에서 일정 시간 차단하는 도구입니다.

```bash
# [서버 deploy]
sudo apt install -y fail2ban
sudo tee /etc/fail2ban/jail.local > /dev/null <<'EOF'
[sshd]
enabled  = true
maxretry = 5
findtime = 10m
bantime  = 1h
EOF
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd      # Currently banned, Total banned 수치 확인
```

`jail.conf`를 직접 고치지 않고 `jail.local`을 만드는 이유는 sshd 설정과 같습니다. 업데이트 때 원본이 바뀌어도 내 설정은 남습니다. 위 설정은 "10분 안에 5번 실패하면 1시간 차단"이라는 뜻입니다.

## 5. 방화벽 (UFW)

UFW(Uncomplicated Firewall)는 리눅스 방화벽(netfilter)을 간단한 명령으로 다루게 해 주는 도구입니다. 원칙은 "들어오는 연결은 전부 막고, 필요한 포트만 연다"입니다.

| 포트 | 용도 | 외부 공개 | 이유 |
|---|---|---|---|
| 22/tcp | SSH | 열기 | 서버 관리 |
| 80/tcp | HTTP | 열기 | HTTPS로 넘기는 redirect, Let's Encrypt 인증 |
| 443/tcp | HTTPS | 열기 | 실제 서비스 |
| 3000/tcp | Node 앱 | 닫기 | Nginx만 접근하면 되므로 127.0.0.1에서만 열림 |
| 5432/tcp | PostgreSQL | 닫기 | 앱만 접근. DB 포트 노출은 사고의 단골 원인 |

**순서가 중요합니다.** SSH를 허용하기 전에 `ufw enable`을 하면 지금 접속이 끊기고 다시 들어올 방법이 업체 웹 콘솔밖에 남지 않습니다.

```bash
# [서버 deploy]
sudo ufw default deny incoming       # 들어오는 연결 기본 차단
sudo ufw default allow outgoing      # 나가는 연결 기본 허용 (apt, git 등)
sudo ufw allow OpenSSH               # 22번. 반드시 enable보다 먼저
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

두 가지를 같이 알아 두면 좋습니다.

첫째, 업체에 따라 서버 밖에 방화벽이 하나 더 있습니다(AWS의 보안 그룹, 업체 콘솔의 Firewall 메뉴 등). 요청은 업체 방화벽을 먼저 지나고 UFW를 지나므로 **두 곳 모두** 열어야 접속됩니다. 사이트가 timeout으로 안 열리면 가장 먼저 볼 곳입니다.

둘째, Docker로 앱을 띄우고 `-p 3000:3000`처럼 포트를 공개하면 그 트래픽은 UFW 규칙보다 먼저 처리되어 **UFW로 막히지 않습니다**(Docker 공식 문서에 명시된 동작입니다). Docker를 쓴다면 `-p 127.0.0.1:3000:3000`처럼 127.0.0.1에만 묶어야 합니다.

## 6. 도메인 연결 (DNS)

도메인 업체 콘솔의 DNS 관리 화면에서 레코드를 추가합니다.

| 타입 | 이름(Host) | 값 | 의미 |
|---|---|---|---|
| A | `@` | `203.0.113.10` | example.com → 서버 IPv4 |
| A | `www` | `203.0.113.10` | www.example.com → 서버 IPv4 |
| AAAA | `@` | 서버 IPv6 | IPv6가 있을 때만. **틀린 값이면 IPv6 사용자만 접속 실패**하므로 모르면 넣지 않음 |

TTL은 다른 DNS 서버가 이 값을 몇 초 동안 기억해 둘지 정하는 값입니다. 처음 연결할 때는 300초(5분) 정도로 짧게 두면 잘못 넣었을 때 빨리 고칠 수 있습니다.

반영됐는지 확인합니다.

```bash
# [로컬]
nslookup example.com          # Windows·macOS 공통. Address: 203.0.113.10
dig +short example.com        # macOS·Linux
```

이 단계를 HTTPS보다 먼저 하는 이유는 10장에서 설명하는 인증서 발급 방식 때문입니다. Let's Encrypt는 "이 도메인으로 접속하면 정말 당신 서버가 응답하는가"를 확인하고 인증서를 내주므로, 도메인이 서버를 가리키지 않으면 발급이 실패합니다.

## 7. 앱 실행 환경 준비 (Node.js 예시)

### 7.1 런타임 설치

Ubuntu 기본 저장소의 Node.js는 버전이 오래된 경우가 많아서 NodeSource 저장소를 추가해 설치합니다. `setup_lts.x`는 그 시점의 최신 LTS 버전을 설치합니다. 다운로드한 스크립트는 바로 실행하지 말고 `less`로 한 번 열어 보는 것이 좋습니다. 관리자 권한으로 실행되는 스크립트이기 때문입니다.

```bash
# [서버 deploy]
curl -fsSL https://deb.nodesource.com/setup_lts.x -o nodesource_setup.sh
less nodesource_setup.sh                 # 내용 확인 (q로 종료)
sudo -E bash nodesource_setup.sh
sudo apt install -y nodejs git
node -v && npm -v
```

다른 언어라면 이 단계만 바꿉니다.

| 앱 | 설치할 패키지 | 실행 방식 |
|---|---|---|
| Node.js | `nodejs` | `node`로 진입 파일 실행 |
| Python (FastAPI) | `python3-venv` | 가상환경 안의 `uvicorn` 실행 |
| Spring Boot | `openjdk-21-jre-headless` | `java -jar`로 빌드된 jar 실행 |

8장의 service 파일에서 `ExecStart` 한 줄이 언어별로 이렇게 바뀝니다. 셋 모두 127.0.0.1의 3000번에서만 듣게 하는 것이 핵심입니다.

```ini
# Node.js
ExecStart=/usr/bin/node server.js
# Python (FastAPI)
ExecStart=/srv/myapp/.venv/bin/uvicorn main:app --host 127.0.0.1 --port 3000
# Spring Boot
ExecStart=/usr/bin/java -jar /srv/myapp/app.jar --server.address=127.0.0.1 --server.port=3000
```

### 7.2 코드 가져오기

앱은 `/srv/myapp`에 둡니다. `/srv`는 리눅스 디렉터리 규약(FHS)에서 "이 서버가 제공하는 서비스의 데이터"를 두는 곳입니다.

```bash
# [서버 deploy]
sudo mkdir -p /srv/myapp
sudo chown deploy:deploy /srv/myapp
git clone https://github.com/<계정>/<저장소>.git /srv/myapp
```

비공개 저장소라면 서버 전용 키를 만들어 GitHub의 **Deploy key**로 등록합니다. Deploy key는 저장소 하나에만 권한이 있고 읽기 전용으로 만들 수 있어서, 서버가 털려도 피해가 그 저장소의 읽기 권한으로 한정됩니다. 개인 계정 키를 서버에 복사하는 것과 비교하면 차이가 큽니다.

```bash
# [서버 deploy]
ssh-keygen -t ed25519 -C "web-1 deploy key" -f ~/.ssh/github_deploy -N ""
cat ~/.ssh/github_deploy.pub
# → GitHub 저장소 Settings > Deploy keys > Add deploy key 에 붙여 넣기 (Allow write access는 체크하지 않음)

cat >> ~/.ssh/config <<'EOF'
Host github.com
  IdentityFile ~/.ssh/github_deploy
  IdentitiesOnly yes
EOF
git clone git@github.com:<계정>/<저장소>.git /srv/myapp
```

### 7.3 예시 앱과 환경 변수

글의 흐름을 확인하기 위한 최소 예시입니다. 외부 패키지 없이 Node.js 기본 모듈만 씁니다.

```javascript
// /srv/myapp/server.js
const http = require('node:http');
const PORT = Number(process.env.PORT) || 3000;

const server = http.createServer((req, res) => {
  if (req.url === '/health') {               // 배포 후 정상 동작 확인용
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    return res.end('ok');
  }
  res.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8' });
  res.end('<h1>Hello from VPS</h1>');
});

// 0.0.0.0이 아니라 127.0.0.1: 같은 서버 안(Nginx)에서만 접근 가능
server.listen(PORT, '127.0.0.1', () => console.log(`listening on 127.0.0.1:${PORT}`));
```

`listen`의 두 번째 인자가 핵심입니다. `0.0.0.0`으로 열면 모든 네트워크 인터페이스에서 접속을 받으므로 방화벽 설정 하나만 잘못돼도 앱이 그대로 인터넷에 노출됩니다. `127.0.0.1`로 열면 방화벽과 상관없이 서버 내부에서만 접근할 수 있습니다. 방어선을 하나 더 두는 셈입니다.

DB 비밀번호, API 키 같은 값은 코드나 Git에 넣지 않고 서버의 환경 변수 파일에 둡니다. 저장소에 한 번 올라간 비밀 값은 커밋을 지워도 이력에 남습니다.

```bash
# [서버 deploy]
sudo tee /etc/myapp.env > /dev/null <<'EOF'
NODE_ENV=production
PORT=3000
DATABASE_URL=postgres://myapp:비밀번호@127.0.0.1:5432/myapp
EOF
sudo chmod 600 /etc/myapp.env     # root만 읽을 수 있게 (systemd가 root 권한으로 읽어서 앱에 넘김)
```

## 8. systemd로 앱 상시 실행

### 8.1 왜 systemd인가

SSH 창에서 `node server.js`를 실행하면 창을 닫는 순간 프로세스도 같이 종료됩니다. 앱이 예외로 죽었을 때나 서버가 재부팅됐을 때도 아무도 다시 띄워 주지 않습니다. Ubuntu의 프로세스 관리자인 systemd에 앱을 서비스로 등록하면 이 세 가지가 모두 해결됩니다.

| 실행 방법 | SSH 종료 후 | 앱이 죽으면 | 서버 재부팅 후 | 로그 |
|---|---|---|---|---|
| `node server.js` | 종료됨 | 그대로 꺼짐 | 꺼짐 | 터미널에만 출력 |
| `nohup node server.js &` | 유지 | 그대로 꺼짐 | 꺼짐 | nohup.out 파일 |
| PM2 | 유지 | 자동 재시작 | 별도 설정 필요 | PM2 로그 |
| systemd | 유지 | 자동 재시작 | 자동 시작 | journald (`journalctl`) |

PM2도 좋은 도구지만, systemd는 OS에 이미 들어 있고 Node가 아닌 앱(Java, Python)에도 똑같이 쓸 수 있어서 이 글에서는 systemd를 씁니다.

### 8.2 service 파일 작성

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=myapp web service
After=network.target

[Service]
Type=simple
User=deploy
WorkingDirectory=/srv/myapp
EnvironmentFile=/etc/myapp.env
ExecStart=/usr/bin/node server.js
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```

| 줄 | 의미 |
|---|---|
| `After=network.target` | 네트워크가 준비된 뒤에 시작 |
| `User=deploy` | root가 아닌 deploy 권한으로 실행. 앱에 취약점이 있어도 피해가 deploy 권한으로 한정됨 |
| `WorkingDirectory` | 앱이 상대 경로로 파일을 찾을 때 기준이 되는 폴더 |
| `EnvironmentFile` | 7.3의 환경 변수 파일을 읽어 앱에 전달 |
| `ExecStart` | 실행 명령. 절대 경로로 써야 함 (`which node`로 확인) |
| `Restart=on-failure` | 비정상 종료(오류 코드, 강제 종료)일 때 다시 실행 |
| `RestartSec=3` | 재시작 전 3초 대기. 시작하자마자 죽는 앱이 CPU를 태우며 무한 반복하는 것을 늦춤 |
| `WantedBy=multi-user.target` | 일반 부팅 때 같이 시작되도록 연결 (`enable`이 이 줄을 사용) |

### 8.3 등록과 확인

```bash
# [서버 deploy]
sudo systemctl daemon-reload            # 새 service 파일을 systemd에 알림 (파일을 고칠 때마다 필요)
sudo systemctl enable --now myapp       # enable: 부팅 시 자동 시작 / --now: 지금 바로 시작
systemctl status myapp                  # Active: active (running) 확인
curl http://127.0.0.1:3000/health       # ok
journalctl -u myapp -f                  # 실시간 로그 (Ctrl+C로 종료)
```

자동 재시작이 실제로 되는지도 한 번 확인해 두면 좋습니다. `sudo systemctl kill -s KILL myapp`으로 프로세스를 강제로 죽인 뒤 3초 후 `systemctl status myapp`을 보면 다시 running 상태로 돌아와 있습니다.

## 9. Nginx reverse proxy

### 9.1 왜 앱 앞에 Nginx를 두나

Node 앱이 443 포트를 직접 열고 HTTPS까지 처리할 수도 있습니다. 그래도 앞에 Nginx를 두는 이유는 다음과 같습니다.

- **TLS 처리**: 인증서 적용과 갱신을 Nginx 한 곳에서 처리하고, 앱은 HTTP만 신경 씁니다. Certbot이 Nginx 설정을 자동으로 고쳐 주는 것도 큰 장점입니다.
- **권한 분리**: 1024번 아래 포트(80, 443)는 기본적으로 root 권한이 있어야 열 수 있습니다. Nginx가 그 포트를 맡으면 앱은 일반 계정으로 3000번에서 돌아도 됩니다.
- **느린 클라이언트 처리**: 느린 모바일 회선의 요청을 Nginx가 다 받아 둔 뒤 앱에 한 번에 넘기므로 앱의 연결이 오래 묶이지 않습니다.
- **확장**: 도메인이나 경로별로 여러 앱을 한 서버에 둘 수 있고, 정적 파일 제공·gzip 압축·요청 크기 제한을 앱 코드 없이 처리합니다.

요청 하나가 지나가는 과정은 이렇습니다.

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant N as Nginx (443)
    participant A as Node 앱 (127.0.0.1:3000)
    B->>N: HTTPS 요청 (암호화됨)
    Note over N: TLS 복호화<br/>Host, X-Forwarded-* 헤더 추가
    N->>A: HTTP 요청 (서버 내부)
    A-->>N: HTTP 응답
    N-->>B: HTTPS 응답 (암호화)
```

### 9.2 설치와 설정

```bash
# [서버 deploy]
sudo apt install -y nginx
curl -I http://127.0.0.1               # HTTP/1.1 200 OK, Server: nginx 확인
```

사이트 설정 파일을 만듭니다. 이 시점에는 HTTP(80)만 설정하고, HTTPS 부분은 10장에서 Certbot이 추가합니다.

```nginx
# /etc/nginx/sites-available/myapp
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;

    client_max_body_size 10m;          # 업로드 최대 크기 (기본 1m)

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

`proxy_set_header` 네 줄이 없으면 앱 입장에서는 모든 요청이 Nginx(127.0.0.1)에서 온 것으로 보입니다. 접속 로그의 IP가 전부 127.0.0.1로 찍히고, 사용자가 HTTPS로 왔는지도 알 수 없어 로그인 후 redirect 주소가 `http://`로 만들어지는 문제가 생깁니다.

| 헤더 | 앱이 알게 되는 것 |
|---|---|
| `Host` | 사용자가 접속한 도메인 |
| `X-Real-IP` | 사용자의 실제 IP |
| `X-Forwarded-For` | 거쳐 온 프록시들을 포함한 IP 목록 |
| `X-Forwarded-Proto` | 사용자가 http로 왔는지 https로 왔는지 |

설정을 켭니다. Ubuntu의 Nginx는 `sites-available`에 설정을 두고, `sites-enabled`에 링크를 걸어 켜고 끄는 구조입니다.

```bash
# [서버 deploy]
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default       # 기본 환영 페이지 끄기 (링크만 지워짐, 원본은 남음)
sudo nginx -t                                  # syntax is ok / test is successful
sudo systemctl reload nginx
curl -I http://example.com                     # 로컬 PC에서 해도 됨. 앱 응답이 오면 성공
```

`nginx -t`는 꼭 습관으로 들입니다. 설정에 오류가 있는 상태로 restart하면 Nginx가 아예 뜨지 않아 서버의 모든 사이트가 내려가지만, `-t`로 먼저 검사하면 그런 일이 없습니다. `reload`는 기존 연결을 끊지 않고 설정만 바꾸므로 `restart`보다 안전합니다.

## 10. HTTPS (Let's Encrypt + Certbot)

### 10.1 인증서가 발급되는 과정

Let's Encrypt는 무료 인증 기관(CA)이고, Certbot은 인증서 발급과 갱신을 자동으로 해 주는 프로그램입니다. 인증 기관은 "이 도메인의 주인이 맞는가"를 확인한 뒤에 인증서를 내주는데, 가장 흔한 방법이 HTTP-01 방식입니다.

```mermaid
sequenceDiagram
    participant C as Certbot (서버)
    participant L as Let's Encrypt
    participant N as Nginx (80)
    C->>L: example.com 인증서 요청
    L-->>C: 확인용 토큰 발급
    C->>N: 토큰 파일을 /.well-known/acme-challenge/ 에 배치
    L->>N: http://example.com/.well-known/acme-challenge/토큰 요청
    N-->>L: 토큰 응답
    L-->>C: 도메인 소유 확인 → 인증서 발급
    C->>N: 443 설정 추가, http→https redirect 설정
```

그림에서 보듯 Let's Encrypt가 인터넷에서 `http://example.com`으로 직접 접속해 봅니다. 그래서 6장의 DNS 연결과 5장의 80번 포트 허용이 먼저 되어 있어야 합니다. 발급이 실패하면 거의 이 두 가지 중 하나입니다.

### 10.2 발급

Certbot 공식 안내는 snap 패키지로 설치하는 방법입니다. apt로 설치한 certbot이 있으면 먼저 지웁니다.

```bash
# [서버 deploy]
sudo apt remove -y certbot                      # 있을 때만. 없으면 건너뜀
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/local/bin/certbot
sudo certbot --nginx -d example.com -d www.example.com
# 이메일 입력(만료 경고 수신용), 약관 동의 후 자동으로 발급과 Nginx 설정 수정
```

끝나면 9.2의 Nginx 설정 파일에 Certbot이 `listen 443 ssl`, 인증서 경로, 그리고 80번으로 온 요청을 443으로 보내는 redirect를 추가해 둔 것을 볼 수 있습니다(`# managed by Certbot` 주석이 붙은 줄).

```bash
# [로컬]
curl -I http://example.com       # 301 Moved Permanently, Location: https://example.com/
curl -I https://example.com      # HTTP/1.1 200 OK
```

### 10.3 자동 갱신

Let's Encrypt 인증서는 유효 기간이 짧습니다. 2026년 현재 기본 90일이고, Let's Encrypt는 이를 2028년까지 45일로 줄이겠다고 발표했습니다. 사람이 손으로 갱신하는 방식은 언젠가 반드시 놓친다는 뜻이라 자동 갱신이 필수입니다. snap으로 설치한 Certbot은 갱신 timer를 함께 등록하므로 따로 cron을 만들 필요가 없습니다. 실제로 갱신이 되는지만 미리 시험합니다.

```bash
# [서버 deploy]
sudo certbot renew --dry-run          # 실제 발급 없이 갱신 과정만 시험. Congratulations 메시지 확인
systemctl list-timers | grep certbot  # 다음 실행 예정 시각 확인
sudo certbot certificates             # 인증서 목록과 만료일
```

## 11. 배포 자동화 (GitHub Actions)

### 11.1 수동 배포를 스크립트로

자동화하기 전에, 사람이 손으로 하던 배포 순서를 스크립트 하나로 만듭니다. 자동화는 이 스크립트를 GitHub가 대신 실행해 주는 것일 뿐입니다.

```bash
#!/usr/bin/env bash
# /srv/myapp/scripts/deploy.sh  (저장소에 포함)
set -euo pipefail            # 한 줄이라도 실패하면 즉시 중단. 반쯤 배포된 상태로 진행하지 않음

main() {
  cd /srv/myapp
  git fetch --prune origin
  git reset --hard origin/main # 서버에서 실수로 고친 파일이 있어도 원격 main과 똑같이 맞춤
  npm ci --omit=dev            # package-lock.json 그대로 설치 (npm install과 달리 버전을 바꾸지 않음)
  sudo systemctl restart myapp

  sleep 2
  curl -fsS http://127.0.0.1:3000/health > /dev/null   # 실패하면 set -e 때문에 스크립트가 오류로 끝남
  echo "deploy ok: $(git rev-parse --short HEAD)"
}
main "$@"; exit
```

전체를 `main` 함수로 감싼 데는 이유가 있습니다. bash는 스크립트를 처음에 다 읽어 두지 않고 실행하면서 조금씩 읽습니다. 그런데 이 스크립트는 저장소 안에 있어서, 중간의 `git reset --hard`가 **실행 중인 자기 자신을 새 버전으로 바꿔 버릴** 수 있습니다. 그러면 bash가 바뀐 파일의 엉뚱한 위치부터 이어 읽습니다. 함수로 감싸면 bash가 함수 정의 전체를 먼저 읽은 뒤 실행하고, 마지막 `exit`가 바뀐 파일을 더 읽지 않게 막습니다. `npm ci`는 `package-lock.json`을 기준으로 설치하므로 이 파일이 저장소에 커밋되어 있어야 합니다.

`git pull` 대신 `fetch` + `reset --hard`를 쓴 이유는 서버의 작업 폴더를 "원격 main의 복사본"으로만 쓰기 위해서입니다. 서버에서 누군가 파일을 고쳐 두었으면 `git pull`은 충돌로 멈추지만, 이 방식은 항상 원격과 같은 상태로 맞춥니다. 반대로 말하면 **서버에서 직접 고친 내용은 배포 때 사라지므로**, 수정은 항상 로컬에서 하고 push해야 합니다.

스크립트 안의 `sudo systemctl restart myapp`은 비밀번호를 물어봅니다. 자동 배포에서는 입력할 사람이 없으므로 **이 명령 하나만** 비밀번호 없이 허용합니다. sudoers 파일은 문법이 틀리면 sudo 자체가 막히므로 반드시 `visudo`로 편집합니다(저장할 때 문법 검사를 해 줌).

```bash
# [서버 deploy]
sudo visudo -f /etc/sudoers.d/deploy-myapp
# 열린 편집기에 아래 한 줄을 넣고 저장
deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart myapp
```

### 11.2 GitHub Actions 전용 SSH 키

GitHub Actions가 서버에 접속할 키는 내 개인 키와 따로 만듭니다. 그리고 서버의 `authorized_keys`에서 이 키가 할 수 있는 일을 **배포 스크립트 실행 하나로 제한**합니다. 키가 유출되더라도 공격자가 할 수 있는 일은 "최신 main을 다시 배포하는 것"뿐이 됩니다.

```bash
# [로컬]
ssh-keygen -t ed25519 -C "github-actions" -f ./gha_deploy -N ""
# gha_deploy     → 비밀 키: GitHub Secrets에 등록 후 로컬 파일은 삭제
# gha_deploy.pub → 공개 키: 서버에 등록
ssh-keyscan -H 203.0.113.10 > known_hosts_for_gha    # 서버의 host key. 2.3에서 확인한 fingerprint와 같은지 확인
```

```bash
# [서버 deploy]  ~/.ssh/authorized_keys 에 한 줄로 추가 (줄바꿈 없이)
command="bash /srv/myapp/scripts/deploy.sh",no-port-forwarding,no-agent-forwarding,no-X11-forwarding,no-pty ssh-ed25519 AAAA...(gha_deploy.pub 내용) github-actions
```

`command=` 옵션이 붙은 키로 접속하면, 접속한 쪽이 어떤 명령을 요청하든 sshd는 지정된 명령만 실행합니다. 나머지 `no-` 옵션은 포트 포워딩과 터미널 할당을 막습니다.

GitHub 저장소의 Settings > Secrets and variables > Actions에서 세 값을 등록합니다.

| Secret 이름 | 값 | 용도 |
|---|---|---|
| `DEPLOY_HOST` | `203.0.113.10` | 접속할 서버 |
| `DEPLOY_SSH_KEY` | `gha_deploy` 파일 내용 전체 | 서버 접속용 비밀 키 |
| `DEPLOY_KNOWN_HOSTS` | `known_hosts_for_gha` 파일 내용 | 접속한 서버가 진짜 내 서버인지 확인 |

`DEPLOY_KNOWN_HOSTS`를 따로 두는 이유가 있습니다. workflow 안에서 매번 `ssh-keyscan`으로 host key를 받아 오면, 그 순간 누군가 중간에서 가짜 서버로 응답해도 그대로 믿게 됩니다. 미리 확인한 값을 넣어 두면 이 문제가 없습니다.

### 11.3 workflow 작성

{% raw %}
```yaml
# .github/workflows/deploy.yml
name: deploy

on:
  push:
    branches: [main]

concurrency: deploy          # 배포가 겹치지 않게 하나씩 실행

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: SSH로 서버 배포 스크립트 실행
        env:
          SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
          KNOWN_HOSTS: ${{ secrets.DEPLOY_KNOWN_HOSTS }}
          HOST: ${{ secrets.DEPLOY_HOST }}
        run: |
          install -m 700 -d ~/.ssh
          printf '%s\n' "$SSH_KEY" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          printf '%s\n' "$KNOWN_HOSTS" > ~/.ssh/known_hosts
          ssh deploy@"$HOST"
```
{% endraw %}

마지막 줄에 실행할 명령이 없는 것은 실수가 아닙니다. 11.2의 `command=` 옵션 때문에 이 키로 접속하면 서버가 알아서 `deploy.sh`를 실행합니다. 스크립트가 실패하면(`/health` 확인 실패 포함) ssh가 오류 코드로 끝나고, GitHub Actions 화면에 빨간 X로 표시됩니다.

전체 흐름은 다음과 같습니다.

```mermaid
flowchart TB
    A["로컬에서<br/>git push origin main"] --> B["GitHub Actions<br/>deploy.yml 실행"]
    B -->|"SSH (gha_deploy 키)"| C["서버 sshd<br/>command= 로 고정"]
    C --> D["deploy.sh<br/>fetch · reset · npm ci"]
    D --> E["systemctl restart myapp"]
    E --> F{"/health<br/>200?"}
    F -->|예| G["배포 성공"]
    F -->|아니오| H["Actions 실패 표시<br/>journalctl로 원인 확인"]
```

## 12. 운영하면서 보는 것들

배포가 끝나면 아래 명령들을 상황에 맞게 씁니다.

| 확인할 것 | 명령 | 언제 |
|---|---|---|
| 앱 상태 | `systemctl status myapp` | 사이트가 이상할 때 가장 먼저 |
| 앱 로그 | `journalctl -u myapp --since "1 hour ago"` | 오류 원인 찾을 때 |
| Nginx 오류 | `sudo tail -f /var/log/nginx/error.log` | 502·504 오류일 때 |
| 디스크 | `df -h` | 주 1회. 로그·빌드 파일이 쌓여 꽉 차면 DB와 앱이 같이 멈춤 |
| 메모리 | `free -h` | 앱이 이유 없이 재시작될 때 (OOM 의심) |
| 방화벽 | `sudo ufw status` | 접속이 timeout일 때 |
| 차단된 IP | `sudo fail2ban-client status sshd` | 가끔. 내 IP가 막혔는지도 확인 |
| 인증서 만료일 | `sudo certbot certificates` | 월 1회 |

백업은 두 겹으로 둡니다. 업체의 스냅샷 기능으로 서버 전체를 주기적으로 저장하고, DB는 `pg_dump` 같은 덤프 파일을 매일 만들어 **서버 밖**(다른 스토리지)에 보관합니다. 서버 안에만 있는 백업은 서버가 망가질 때 같이 사라집니다.

서버 밖에서 사이트가 살아 있는지 확인하는 업타임 모니터링(UptimeRobot, Better Stack 등의 무료 요금제)도 하나 걸어 두면, 사이트가 내려갔을 때 사용자보다 먼저 알 수 있습니다.

## 13. 자주 만나는 문제

| 증상 | 흔한 원인 | 확인과 해결 |
|---|---|---|
| 브라우저에 502 Bad Gateway | 앱이 꺼져 있거나 포트가 다름 | `systemctl status myapp`로 앱 상태 확인. 앱이 켜져 있으면 Nginx `proxy_pass`의 포트와 앱 포트가 같은지 확인 |
| 접속이 timeout | 업체 방화벽 또는 UFW에서 막힘 | `sudo ufw status`와 업체 콘솔 방화벽 두 곳에서 80·443 허용 |
| Permission denied (publickey) | 키 미등록, 파일 권한 | `ssh -v`로 어떤 키를 시도하는지 확인. 서버의 `~/.ssh`는 700, `authorized_keys`는 600, 소유자는 해당 계정이어야 함 |
| Certbot 발급 실패 | DNS 미반영, 80번 막힘 | `nslookup`으로 IP 확인, `curl -I http://도메인`으로 80번 응답 확인 |
| 재부팅 후 사이트 안 뜸 | `enable`을 안 함 | `systemctl is-enabled myapp`이 disabled면 `sudo systemctl enable myapp` |
| npm ci 중 Killed | 메모리 부족(OOM) | `sudo dmesg`에 Out of memory 기록 확인. swap 추가(3.4) 또는 사양 상향 |
| 413 Request Entity Too Large | 업로드가 Nginx 제한 초과 | Nginx 설정의 `client_max_body_size` 늘리기 |
| 앱 로그의 IP가 전부 127.0.0.1 | 프록시 헤더 미설정, 앱이 헤더를 안 믿음 | 9.2의 헤더 설정 확인. Express는 `app.set('trust proxy', 1)` 추가 |

## 14. 마치며

정리하고 보면 한 일은 많지만, 대부분 "서버를 처음 만든 날 한 번"만 하는 작업입니다. 그 뒤로는 로컬에서 코드를 고치고 push하면 workflow가 끝나는 대로 서비스에 반영되고, 서버에는 로그를 보러 가끔 들어가는 정도가 됩니다.

다음 서버를 만들 때 빠뜨리지 않도록 확인 목록으로 남겨 둡니다.

| 확인 | 항목 |
|---|---|
| ☐ | root 로그인, 비밀번호 로그인이 꺼져 있다 (`sshd -T`로 확인) |
| ☐ | UFW에서 22·80·443만 열려 있다 |
| ☐ | 앱과 DB는 127.0.0.1에서만 듣고 있다 (`sudo ss -tlnp`로 확인) |
| ☐ | 비밀 값은 Git이 아니라 `/etc/myapp.env`에 있고 권한이 600이다 |
| ☐ | 앱이 systemd로 enable되어 재부팅 후에도 뜬다 |
| ☐ | `certbot renew --dry-run`이 성공한다 |
| ☐ | 배포 키는 `command=`로 배포 스크립트만 실행할 수 있다 |
| ☐ | 서버 밖에 백업이 있다 |

## 참고 자료

- Ubuntu Server documentation — <https://ubuntu.com/server/docs>
- Ubuntu release cycle (LTS 지원 기간) — <https://ubuntu.com/about/release-cycle>
- OpenBSD sshd_config(5) 매뉴얼 — <https://man.openbsd.org/sshd_config>
- Nginx `ngx_http_proxy_module` 문서 — <https://nginx.org/en/docs/http/ngx_http_proxy_module.html>
- Certbot 설치 안내 (Nginx, snap) — <https://certbot.eff.org/instructions?ws=nginx&os=snap>
- Let's Encrypt, "Decreasing Certificate Lifetimes to 45 Days" — <https://letsencrypt.org/2025/12/02/from-90-to-45>
- Docker, Packet filtering and firewalls — <https://docs.docker.com/engine/network/packet-filtering-firewalls/>
- NodeSource distributions — <https://github.com/nodesource/distributions>
- GitHub Actions 문서 — <https://docs.github.com/actions>
