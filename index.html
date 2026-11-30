[index.html](https://github.com/user-attachments/files/35618335/index.html)
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>리눅스 기말 정리 (5·6·10장)</title>
<style>
:root{--bg:#fafaf7;--fg:#1f2328;--mut:#5f6670;--card:#fff;--bd:#dcdcd4;--ac:#b4442f;--acbg:#fbe9e4;--code:#f0efe8}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#17181a;--fg:#e8e6e1;--mut:#9a9ea5;--card:#212326;--bd:#3a3d41;--ac:#f08a74;--acbg:#3a2723;--code:#2a2c2f}}
:root[data-theme="dark"]{--bg:#17181a;--fg:#e8e6e1;--mut:#9a9ea5;--card:#212326;--bd:#3a3d41;--ac:#f08a74;--acbg:#3a2723;--code:#2a2c2f}
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--fg);font:15px/1.65 -apple-system,"Apple SD Gothic Neo","Malgun Gothic","Noto Sans KR",sans-serif}
main{max-width:860px;margin:0 auto;padding:16px}
h1{font-size:22px;margin:8px 0 2px}
.sub{color:var(--mut);margin:0 0 12px}
nav{display:flex;gap:6px;position:sticky;top:env(safe-area-inset-top,0px);background:var(--bg);padding:8px 0;z-index:5;flex-wrap:wrap}
nav button{flex:1;min-width:70px;padding:8px;border:1px solid var(--bd);background:var(--card);color:var(--fg);border-radius:8px;font:inherit;cursor:pointer}
nav button.on{background:var(--ac);color:#fff;border-color:var(--ac)}
section{display:none}section.on{display:block}
h2{font-size:17px;margin:22px 0 6px;border-left:4px solid var(--ac);padding-left:8px}
.box{background:var(--card);border:1px solid var(--bd);border-radius:10px;padding:10px 14px;margin:8px 0}
.key{background:var(--acbg);border-radius:10px;padding:8px 14px;margin:8px 0}
.key b:first-child{color:var(--ac)}
code{background:var(--code);padding:1px 5px;border-radius:4px;font-family:ui-monospace,Menlo,Consolas,monospace;font-size:13px}
.tw{overflow-x:auto}
table{border-collapse:collapse;width:100%;margin:6px 0;font-size:14px}
th,td{border:1px solid var(--bd);padding:5px 8px;text-align:left;vertical-align:top}
th{background:var(--code)}
ul{padding-left:20px;margin:4px 0}
details{background:var(--card);border:1px solid var(--bd);border-radius:8px;padding:8px 12px;margin:6px 0}
summary{cursor:pointer;font-weight:600}
.note{color:var(--mut);font-size:13px}
</style>
</head>
<body>
<main>
<h1>리눅스 기말 정리</h1>
<p class="sub">5장 접근 권한 · 6장 프로세스 · 10장 사용자 관리 (교안 기준)</p>
<nav id="tabs">
<button data-t="c5" class="on">5장</button><button data-t="c6">6장</button><button data-t="c10">10장</button><button data-t="q">퀴즈</button>
</nav>

<section id="c5" class="on">
<h2>파일 속성 <code>ls -l</code></h2>
<div class="box"><code>-rw-r--r-- 1 root root 223 11월 8 23:13 /etc/hosts</code><br>
① 종류(<code>-</code> 파일, <code>d</code> 디렉터리) ② 접근 권한 ③ 하드 링크 수 ④ 소유자 ⑤ 소유 그룹 ⑥ 크기(byte) ⑦ 수정일 ⑧ 파일명<br>
<span class="note">file: 파일 종류 확인 / groups: 소속 그룹 확인</span></div>

<h2>권한의 의미</h2>
<div class="tw"><table><tr><th></th><th>파일</th><th>디렉터리</th></tr>
<tr><td>r 읽기</td><td>읽기·복사</td><td><code>ls</code>로 목록 보기</td></tr>
<tr><td>w 쓰기</td><td>수정·이동·삭제(디렉터리 w 필요)</td><td>파일 생성·삭제</td></tr>
<tr><td>x 실행</td><td>실행(스크립트·실행파일)</td><td><code>cd</code> 가능, 파일 이동·복사</td></tr></table></div>
<p>표기: 소유자(u) / 그룹(g) / 기타(o) 순 3자씩. 예) <code>rw-r--r--</code>

<h2>기호 모드 <code>chmod [-R] 권한 파일</code></h2>
<ul><li>대상: <code>u</code> 소유자, <code>g</code> 그룹, <code>o</code> 기타, <code>a</code> 전체</li>
<li>연산: <code>+</code> 부여, <code>-</code> 제거, <code>=</code> 설정(그대로 지정)</li>
<li>예) <code>u-w</code> · <code>g+wx</code> · <code>go-x</code> · <code>a+x</code> · <code>u+w,g-w</code> (쉼표로 여러 개)</li>
<li><code>-R</code>: 하위 디렉터리까지 변경</li></ul>

<h2>숫자 모드</h2>
<div class="key"><b>⭐ 암기</b> r=4, w=2, x=1 → 합산. 항상 <b>세 자리</b>로 쓰며 u·g·o 순서.</div>
<div class="tw"><table><tr><th>rwx</th><th>rw-</th><th>r-x</th><th>r--</th><th>-wx</th><th>-w-</th><th>--x</th><th>---</th></tr>
<tr><td>7</td><td>6</td><td>5</td><td>4</td><td>3</td><td>2</td><td>1</td><td>0</td></tr></table></div>
<ul><li><code>rwxr-xr-x</code>=755, <code>rw-r--r--</code>=644, <code>rwx------</code>=700, <code>rw-r-----</code>=640, <code>r--------</code>=400, <code>rwxrwxrwx</code>=777</li>
<li>교안 예: 644 → <code>u-w</code> → 444 → <code>g+wx</code> → 474</li></ul>

<h2>기본 권한 umask</h2>
<div class="key"><b>⭐ 핵심</b> umask = <b>부여하지 않을</b> 권한. 최대 권한: 파일 <b>666</b>, 디렉터리 <b>777</b>에서 마스크를 뺀다.</div>
<div class="tw"><table><tr><th>umask</th><th>파일</th><th>디렉터리</th><th>의미</th></tr>
<tr><td>022</td><td>644</td><td>755</td><td>그룹·기타는 읽기만</td></tr>
<tr><td>002 (교안 기본)</td><td>664</td><td>775</td><td>기타의 쓰기만 제거</td></tr>
<tr><td>077</td><td>600</td><td>700</td><td>그룹·기타 권한 모두 제거</td></tr>
<tr><td>027</td><td>640</td><td>750</td><td>그룹 읽기·실행, 기타 제거</td></tr></table></div>
<p>명령: <code>umask</code>(값 출력) · <code>umask -S</code>(문자로 출력) · <code>umask 077</code>(변경). 진리표: 요청 1·마스크 1 → 0, 요청 1·마스크 0 → 1. 파일·디렉터리 둘 다 적용해 보고 정할 것.</p>

<h2>특수 권한 (맨 앞 4번째 자리)</h2>
<div class="tw"><table><tr><th>종류</th><th>값</th><th>동작</th><th>표시·예</th></tr>
<tr><td>SetUID</td><td>4</td><td>실행 중 <b>파일 소유자</b> 권한으로 실행</td><td>소유자 x 자리 <code>s</code> · <code>chmod 4755</code> · <code>/usr/bin/passwd</code>(root 소유라 /etc/shadow 수정 가능)</td></tr>
<tr><td>SetGID</td><td>2</td><td>실행 중 <b>소유 그룹</b> 권한으로 실행</td><td><code>chmod 2755</code></td></tr>
<tr><td>스티키 비트</td><td>1</td><td>디렉터리에 설정. 누구나 생성 가능, <b>남이 만든 파일은 삭제 불가</b></td><td><code>drwxrwxrwt</code> · <code>/tmp</code></td></tr></table></div>
</section>

<section id="c6">
<h2>프로세스 개념</h2>
<ul><li>프로세스 = 실행 중인 프로그램, 고유 번호 <b>PID</b>, 부모 번호 <b>PPID</b>. 부모가 자식 생성 → 자식은 종료 시 결과를 부모에게 반환</li>
<li>부팅 시 스케줄러가 실행하는 <b>systemd, kthreadd</b>만 부모가 없음</li>
<li><b>데몬</b>: 특정 서비스 제공(TTY가 <code>?</code>), 커널이 실행</li>
<li><b>고아(orphan)</b>: 부모가 먼저 종료된 자식 → <b>1번 프로세스</b>가 새 부모</li>
<li><b>좀비(zombie)</b>: 자식은 끝났는데 프로세스 테이블에 남음. STAT <code>Z</code>, <code>defunct</code>. 많아지면 새 프로세스 실행 불가</li></ul>

<h2>ps 옵션</h2>
<div class="tw"><table><tr><th>명령</th><th>의미</th></tr>
<tr><td><code>ps</code></td><td>현재 셸/터미널의 내 프로세스</td></tr>
<tr><td><code>ps -f</code></td><td>UID, PID, PPID, C(CPU%), STIME, TTY, TIME, CMD</td></tr>
<tr><td><code>ps -ef</code> / <code>ps ax</code></td><td>시스템 전체 프로세스 (-ef 자세히)</td></tr>
<tr><td><code>ps aux</code></td><td>전체 + USER, %CPU, %MEM, VSZ(가상 KB), RSS(물리 KB), STAT, START</td></tr>
<tr><td><code>ps a</code> / <code>ps au</code></td><td>터미널에서 실행한 프로세스 / 상세</td></tr>
<tr><td><code>ps -u 사용자</code> · <code>ps -p PID</code></td><td>특정 사용자 · 특정 PID</td></tr></table></div>
<p>옵션 스타일: 유닉스(<code>-ef</code>, 붙임표 1개) / BSD(<code>aux</code>, 붙임표 없음) / GNU(<code>--pid</code>, 붙임표 2개)</p>
<div class="key"><b>⭐ STAT</b> R 실행 중 · S 대기(sleep) · T 정지 · Z 좀비 · s 세션 리더 · + 포그라운드 그룹 · l 멀티스레드</div>
<h2>검색: grep · pgrep</h2>
<ul><li><code>ps -ef | grep bash</code></li>
<li><code>pgrep [-x 정확히 일치 | -n 가장 최근 | -u 사용자 | -l PID+이름 | -t 단말기] 패턴</code></li>
<li>자세히: <code>ps -fp $(pgrep -x bash)</code></li></ul>

<h2>시그널 &amp; 종료</h2>
<div class="tw"><table><tr><th>시그널</th><th>번호</th><th>의미</th></tr>
<tr><td>SIGHUP</td><td>1</td><td>터미널 연결 끊김</td></tr>
<tr><td>SIGINT</td><td>2</td><td>Ctrl+C</td></tr>
<tr><td>SIGQUIT</td><td>3</td><td>Ctrl+\ (종료+코어덤프)</td></tr>
<tr><td>SIGKILL</td><td>9</td><td>무시 불가, <b>강제 종료</b></td></tr>
<tr><td>SIGALRM</td><td>14</td><td>알람</td></tr>
<tr><td>SIGTERM</td><td>15</td><td><b>kill 기본 시그널</b>, 정리 후 종료(안 죽을 수 있음)</td></tr></table></div>
<ul><li><code>kill PID</code> → 안 되면 <code>kill -9 PID</code> · <code>kill -l</code>(시그널 목록)</li>
<li><code>pkill 이름</code>: PID 대신 명령 이름으로 종료</li>
<li><b>top</b> 내부 명령: <code>h/?</code> 도움말, <code>k</code> 종료(PID 질문), <code>n</code> 표시 개수, <code>p</code> CPU순, <code>M</code> 메모리순, <code>u</code> 사용자, <code>q</code> 종료</li></ul>

<h2>포그라운드 · 백그라운드 · 작업 제어</h2>
<div class="tw"><table><tr><th>동작</th><th>방법</th></tr>
<tr><td>백그라운드 실행</td><td><code>명령 &amp;</code></td></tr>
<tr><td>일시 정지(종료 아님)</td><td><code>Ctrl+Z</code> 또는 <code>stop %n</code></td></tr>
<tr><td>백그라운드로 전환 / 포그라운드로 전환</td><td><code>bg %n</code> / <code>fg %n</code></td></tr>
<tr><td>작업 목록</td><td><code>jobs</code> (+ 가장 최근, - 그 직전)</td></tr>
<tr><td>종료</td><td>포그라운드 <code>Ctrl+C</code> · 백그라운드 <code>kill %n</code> 또는 PID</td></tr>
<tr><td>로그아웃 후에도 유지</td><td><code>nohup 명령 &amp;</code> (출력은 nohup.out, 리다이렉션하면 지정 파일)</td></tr></table></div>
<p>백그라운드 + 출력 저장: <code>find / -name passwd &gt; pw.dat 2&gt;&amp;1 &amp;</code></p>

<h2>작업 예약 ① at (1회)</h2>
<ul><li><code>at 07:00 pm</code> → 명령 입력 → <b>Ctrl+D</b>로 종료. 시간 예: <code>4pm + 3 days</code>, <code>1am tomorrow</code>, <code>10am Jul 31</code></li>
<li>목록 <code>at -l</code> = <code>atq</code> / 삭제 <code>at -d 번호</code> = <code>atrm 번호</code> / <code>-m</code> 완료 메일 / <code>-f 파일</code></li>
<li>작업 파일: /var/spool/cron/atjobs</li>
<li><div class="key"><b>⭐ 제한</b> <code>/etc/at.allow</code> 있으면 거기 사용자만(deny 무시) → 없으면 <code>/etc/at.deny</code> 사용자 제외 전원 → <b>둘 다 없으면 root만</b>. 양쪽에 있으면 allow 적용. 초기 설정은 빈 at.deny(전원 허용)</div></li></ul>

<h2>작업 예약 ② crontab (반복)</h2>
<div class="box"><code>분(0~59) 시(0~23) 일(1~31) 월(1~12) 요일(0~6) 작업</code><br>예) <code>30 23 1 * * /bin/ls -l ~user1 &gt; ~user1/cron.out</code> → 매월 1일 23:30</div>
<ul><li><code>crontab -e</code> 편집(VISUAL/EDITOR 환경변수의 편집기) · <code>-l</code> 목록 · <code>-r</code> 삭제 · <code>-u 사용자</code></li>
<li>저장 위치: /var/spool/cron/crontabs/사용자명</li>
<li><div class="key"><b>⭐ 제한</b> <code>/etc/cron.allow</code> 있으면 거기 사용자만 → 없고 <code>cron.deny</code> 있으면 거기 없는 사용자 → <b>둘 다 없으면 관리자만</b>. (cron.deny는 기본 존재, cron.allow는 관리자가 만듦)</div></li></ul>
</section>

<section id="c10">
<h2>계정 관련 파일</h2>
<div class="tw"><table><tr><th>파일</th><th>구조 (: 구분)</th></tr>
<tr><td><code>/etc/passwd</code> (7항목)</td><td>로그인ID : x : UID : GID : 설명 : 홈 디렉터리 : 로그인 셸</td></tr>
<tr><td><code>/etc/shadow</code> (9항목, root만 열람)</td><td>ID : 암호(암호화) : 최종 변경일(1970-01-01 기준 일수) : MIN : MAX : WARNING : INACTIVE : EXPIRE : Flag(예약)</td></tr>
<tr><td><code>/etc/group</code> (4항목)</td><td>그룹명 : x : GID : 멤버(쉼표, 2차 그룹)</td></tr>
<tr><td><code>/etc/gshadow</code> (4항목)</td><td>그룹명 : 그룹 암호 : 관리자 : 멤버 (리눅스 전용)</td></tr></table></div>
<ul><li><b>UID</b>: 0 root, 1 daemon, 2 bin, 7 lp… 0~999·65534는 시스템용, <b>일반 사용자는 1000부터</b>. ID가 달라도 UID가 같으면 같은 사용자로 취급</li>
<li>passwd의 GID = 기본 그룹, /etc/group 멤버 = 2차 그룹</li>
<li><b>패스워드 에이징</b>: MIN(변경 후 최소 사용일) · MAX(최대 사용일) · WARNING(만료 전 경고일) · INACTIVE(만료 후 로그인 허용일, -1이면 비활성, 0이면 만료 즉시 잠김) · EXPIRE(계정 만료일)</li>
<li><code>/etc/login.defs</code>: 계정 설정 기본값 / <code>/etc/default/useradd</code>: useradd 기본값(GROUP=100 users, HOME, INACTIVE, EXPIRE, SHELL, SKEL, CREATE_MAIL_SPOOL) / <code>/etc/skel</code>: 계정 생성 시 홈에 <b>자동 복사</b>될 기본 환경 파일</li></ul>

<h2>계정 관리 명령</h2>
<div class="tw"><table><tr><th>명령</th><th>핵심</th></tr>
<tr><td><code>useradd</code></td><td>계정 생성. <code>-D</code> 기본값 확인. 옵션: <code>-u</code> UID, <code>-g</code> 기본 GID, <code>-G</code> 2차 그룹, <code>-s</code> 셸, <code>-d</code> 홈, <code>-c</code> 설명 <span class="note">(옵션 글자는 교안 그림 기준 보충)</span>. 생성 후 <code>passwd 계정</code>으로 암호 설정</td></tr>
<tr><td><code>adduser</code></td><td>대화형(우분투 스크립트). 예) UID 지정해 user5 생성</td></tr>
<tr><td><code>usermod</code></td><td>UID(<code>-u</code>), 홈(<code>-d</code>), 로그인ID(<code>-l</code>), 셸 등 수정. <code>-o</code>: UID 중복 허용(특별한 경우만). <b>-d·-l은 디렉터리/파일을 자동 이동하지 않음</b> → 직접 생성·이동</td></tr>
<tr><td><code>chage</code></td><td>패스워드 에이징 전용 관리 (useradd, usermod, passwd로도 설정 가능)</td></tr>
<tr><td><code>userdel</code></td><td>계정만 삭제. <code>-r</code>: <b>홈 디렉터리까지</b> 삭제. 다른 위치의 소유 파일은 UID로 검색해 삭제 권장(<code>find / -uid 2001</code>)</td></tr></table></div>

<h2>그룹 관리 명령</h2>
<div class="tw"><table><tr><th>명령</th><th>핵심</th></tr>
<tr><td><code>groupadd</code></td><td>옵션 없으면 마지막 GID 다음 번호. <code>-g</code> GID 지정, <code>-o</code> 중복 허용</td></tr>
<tr><td><code>addgroup</code></td><td>/etc/adduser.conf의 FIRST_GID=1000부터. <code>--gid</code> 지정</td></tr>
<tr><td><code>groupmod</code></td><td><code>-g</code> GID 변경, <code>-n</code> 이름 변경</td></tr>
<tr><td><code>groupdel</code></td><td>그룹 삭제</td></tr>
<tr><td><code>gpasswd</code></td><td><code>-a</code> 멤버 추가, <code>-d</code> 멤버 삭제, 그룹 암호 설정, <code>-r</code> 암호 제거</td></tr>
<tr><td><code>newgrp 그룹</code></td><td>현재 소속 그룹 변경. 2차 그룹이면 바로 변경, <b>소속이 아니면 그룹 암호</b> 요구</td></tr></table></div>

<h2>사용자 정보 · 권한</h2>
<div class="key"><b>⭐ UID vs EUID</b> UID(RUID)=로그인한 계정의 UID, EUID=<b>현재 명령을 수행하는 주체</b>의 UID. SetUID 실행파일 실행 시, <code>su</code>로 전환 시 둘이 달라짐.<br>
UID 확인: <code>who am i</code>, <code>who -m</code> / EUID 확인: <code>whoami</code>, <code>id</code></div>
<ul><li><code>who</code>: 접속자(<code>-H</code> 제목, <code>-q</code> 인원·계정, <code>-b</code> 마지막 부팅, <code>-r</code> 런레벨) · <code>w</code>: who + 활동·CPU·로드 · <code>last</code>: 로그인/로그아웃 이력 · <code>groups [사용자]</code>: 소속 그룹</li>
<li><code>su</code>: 계정 전환(root면 <b>모든 권한</b>) vs <code>sudo</code>: <b>허용된 특정 작업만</b> root 권한</li>
<li><code>/etc/sudoers</code>: root는 어디서나 모든 명령. 특정 사용자에게 줄 때 명령은 <b>절대 경로</b>, 여러 개는 쉼표. 암호 생략은 NOPASSWD 설정. 전체 권한 부여는 위험(암호 유출 = root 유출)</li>
<li><code>passwd -l</code> 잠금(shadow 암호 앞 <code>!!</code>) · <code>-u</code> 해제(<code>!</code> 삭제) · <code>-d</code> 암호 삭제</li>
<li><code>chown 소유자[:그룹] 파일</code> (root 권한, <code>-R</code> 하위 포함) · <code>chgrp 그룹 파일</code> · 예) <code>chown user1:han01 hosts</code></li>
<li><b>디스크 쿼터</b>: 사용자·그룹별 디스크 사용량 제한(사용 용량 또는 파일 수로 설정)</li></ul>
<p class="note">※ 10장 교안은 명령 입력·출력이 그림이라 일부 옵션 글자는 일반 리눅스 지식으로 보충했어요. 시험 범위 확인용으로 교안 그림도 한 번 훑어보세요.</p>
</section>

<section id="q">
<h2>셀프 퀴즈 (눌러서 정답 확인)</h2>
<details><summary>1. umask가 027일 때 새 파일과 디렉터리의 권한은?</summary>파일 640, 디렉터리 750 (666−027, 777−027)</details>
<details><summary>2. rwxr-x-w- 를 숫자로?</summary>752</details>
<details><summary>3. 소유자 x는 유지하고 그룹·기타의 쓰기 권한만 제거하는 기호 모드 명령은?</summary><code>chmod go-w 파일</code></details>
<details><summary>4. SetUID가 걸린 파일을 표시하는 방법과 대표 예는?</summary>소유자 실행 자리에 <code>s</code>, 숫자는 4xxx. 예: /usr/bin/passwd</details>
<details><summary>5. 부모가 먼저 죽은 프로세스, 자식이 끝났는데 테이블에 남은 프로세스의 이름은?</summary>고아(1번 프로세스가 입양), 좀비(STAT Z, defunct)</details>
<details><summary>6. kill 기본 시그널과 무시할 수 없는 시그널 번호는?</summary>기본 15(SIGTERM), 강제 종료 9(SIGKILL)</details>
<details><summary>7. 실행 중인 sleep 100을 백그라운드로 보내려면?</summary>Ctrl+Z로 정지 → <code>bg %1</code> (되돌리기는 <code>fg %1</code>)</details>
<details><summary>8. at.allow와 at.deny가 모두 없으면?</summary>root만 at 사용 가능</details>
<details><summary>9. 매주 월요일 03:15에 실행하는 crontab 한 줄은?</summary><code>15 3 * * 1 명령</code></details>
<details><summary>10. /etc/shadow의 INACTIVE가 -1이면?</summary>INACTIVE 기능 비활성화(0이면 만료 즉시 잠김)</details>
<details><summary>11. userdel로 홈 디렉터리까지 지우는 옵션은?</summary><code>-r</code></details>
<details><summary>12. UID와 EUID가 달라지는 두 경우는?</summary>SetUID 실행파일 실행, su로 다른 계정 전환</details>
<details><summary>13. 소속이 아닌 그룹으로 newgrp 하면?</summary>그룹 암호를 물어봄</details>
<details><summary>14. 스티키 비트가 설정된 디렉터리의 특징은?</summary>누구나 파일 생성 가능, 다른 사용자가 만든 파일은 삭제 불가 (예: /tmp)</details>
</section>
</main>
<script>
document.getElementById('tabs').addEventListener('click',function(e){
var b=e.target.closest('button');if(!b)return;
document.querySelectorAll('nav button').forEach(function(x){x.classList.toggle('on',x===b)});
document.querySelectorAll('section').forEach(function(s){s.classList.toggle('on',s.id===b.dataset.t)});
window.scrollTo(0,0);});
</script>
</body>
</html>
