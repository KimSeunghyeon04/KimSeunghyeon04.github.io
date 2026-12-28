---
title: "타율이 같으면 다 같은 타자일까?"
description: "브랜치 리키는 출루와 장타를 어떻게 공격 점수에 반영했을까? 타율에서 출발해 리키의 식을 따라가고, 2026년 KBO 타자별·팀별 기록으로 직접 계산해 본다."
date: 2026-12-09 00:00:00 +0900
categories: [세이버메트릭스, 타율에서 wRC+까지]
tags: [kbo, 타율, 출루율, 장타율]
published: true
math: true
---

야구에서 타자의 수준을 이야기할 때 가장 익숙한 숫자는 타율이다. 10타수에 안타 3개꼴인 ‘3할 타자’는 오랫동안 좋은 타자를 가리키는 말이었다. 타율은 안타 수를 타수로 나눈 값인데, 공식 기록에서 타수는 다음과 같이 센다. 이때 볼넷에는 고의4구도 포함한다.[^rules]

$$
\begin{equation}
\begin{aligned}
\text{타수} &= \text{타석} - \text{볼넷} - \text{몸에 맞는 공} \\
&\quad - \text{희생번트} - \text{희생플라이} \\
&\quad - \text{타격방해} - \text{주루방해}
\end{aligned}
\label{eq:타수}
\end{equation}
$$

그런데 100타수에서 단타만 30개 친 타자와 홈런만 30개 친 타자를 똑같은 3할 타자라고 해도 될까? 볼넷은 또 어떤가. 주자가 없을 때는 단타를 치든 볼넷을 고르든 똑같이 1루에 나가는데 타율에는 단타만 반영된다.

그럼 출루와 장타를 타자 성적에 어떻게 반영하면 좋을까? 이 두 가지를 한꺼번에 따져 본 글이 벌써 70년도 더 전에 나왔다.

## 팀이 낸 점수에서 시작하다

1954년 8월 2일, 피츠버그 단장이던 브랜치 리키는 《LIFE》에 〈Goodby to Some Old Baseball Ideas〉라는 글을 실었다. 리키가 처음 공격과 수비를 가늠한 기준은 점수였다. 팀이 경기당 몇 점을 냈는지를 공격으로, 몇 점을 내줬는지를 수비로 봤다.[^rickey]

리키는 앨런 로스와 함께 기록을 모았다. 로스는 1947년 리키가 이끌던 브루클린 다저스에서 투구와 타석을 기록하고, 좌완과 우완을 상대할 때 타자 성적이 어떻게 달라지는지, 볼카운트마다 어떤 결과가 나오는지 따로 집계해 왔다. 두 사람은 메이저리그 양대 리그의 20년치 기록을 팀과 시즌별로 모아 수학자들에게 상관분석을 맡겼다. 팀이 경기당 낸 점수에서 내준 점수를 뺀 값은 최종 순위와 밀접하게 움직였다.[^roth] [^rickey] [^fair-catambay]

리키가 예로 든 1953년 내셔널리그에서 우승팀 브루클린은 경기당 4.45점을 내줬지만 6.16점을 냈다. 밀워키는 리그에서 가장 적은 3.75점을 내줬지만 경기당 득점은 4.70점이었고, 2위로 시즌을 마쳤다.

여기까지는 나도 알겠다. 점수를 많이 내고 적게 주면 그만큼 많이 이길 테니까. 그럼 브루클린처럼 점수를 많이 내는 팀을 만들려면 타자들 기록에서 뭘 봐야 할까? 리키가 《LIFE》 글 첫머리에 실은 식을 우리말로 옮겨 봤다. 아래에서 사구는 몸에 맞는 공이다.[^rickey] [^fair-catambay]

$$
\begin{equation}
\begin{aligned}
\text{공격}-\text{수비} &= G \\[6pt]
\text{공격} &= \frac{\text{안타}+\text{볼넷}+\text{사구}}{\text{타수}+\text{볼넷}+\text{사구}} \\
  &\quad + \frac{3}{4}\frac{(\text{루타}-\text{안타})}{\text{타수}} \\
  &\quad + \frac{\text{득점}}{\text{안타}+\text{볼넷}+\text{사구}} \\[6pt]
\text{수비} &= \frac{\text{피안타}}{\text{상대 타수}} \\
  &\quad + \frac{\text{허용 볼넷}+\text{허용 사구}}{\text{상대 타수}+\text{허용 볼넷}+\text{허용 사구}} \\
  &\quad + \frac{\text{자책점}}{\text{피안타}+\text{허용 볼넷}+\text{허용 사구}} \\
  &\quad - \frac{\text{탈삼진}}{8(\text{상대 타수}+\text{허용 볼넷}+\text{허용 사구})} \\
  &\quad - \text{야수 수비}
\end{aligned}
\label{eq:리키}
\end{equation}
$$

리키는 공격에서 수비를 뺀 $$G$$가 팀의 효율을 나타낸다고 했다. 이 값이 몇 승에 해당하는지는 위 식만으로는 알 수 없다.[^rickey]

맨 끝의 야수 수비는 어떻게 셌을까? 리키는 수비 범위가 좁은 야수 얘기를 꺼냈다. 빠른 야수라면 잡았을 타구를 아예 따라가지 못하면 안타가 된다. 실책은 하나도 안 늘었으니 수비율만 봐서는 그 차이를 알 수 없다. 정작 이 항에 무슨 값을 넣으면 될지는 글에 나오지 않는다.[^rickey] [^fair-catambay]

## 리키가 공격 점수를 계산한 방법

길어 보이지만 공격 쪽만 떼어 놓고 보면 세 가지다. 타자가 얼마나 자주 나갔는지, 안타를 쳤을 때 몇 루를 더 갔는지, 그렇게 나가서 몇 점을 냈는지를 하나씩 따진다.[^rickey]

### 첫째 항 출루율

리키가 예로 든 1953년의 스탠 뮤지얼은 593타수 200안타로 타율 **.337**을 기록했다. 그런데 이 타율에 반영되지 않은 볼넷이 무려 105개나 된다.[^musial]

리키는 타율의 분자와 분모에 각각 볼넷과 몸에 맞는 공을 더하고 이 비율을 *On Base Average*(OBA)라고 불렀다. 뮤지얼의 출루율은 **.437**이다.[^rickey] [^maclean] 지금 쓰는 출루율(OBP, On-base Percentage)은 리키가 센 기회에 희생플라이까지 더한다.[^rules]

$$
\begin{equation}
\text{출루율} = \frac{\text{안타} + \text{볼넷} + \text{사구}}{\text{타수} + \text{볼넷} + \text{사구} + \text{희생플라이}}
\label{eq:출루율}
\end{equation}
$$

그런데 희생플라이는 왜 분모에 들어갈까? 희생번트도 똑같이 ‘희생’이라는 이름을 달고 있는데 이쪽은 아예 계산에서 빠진다.

가령 1사 3루에서 타자가 외야 깊숙이 뜬공을 쳤다고 해 보자. 외야수가 공을 잡고 3루 주자가 홈에 들어오면 희생플라이다. 그런데 3루 주자의 발이 너무 느려서 홈에 들어올 엄두도 못 냈다면? 똑같은 공을 쳤는데 앞에 나가 있던 주자의 발에 따라 내 타율이 떨어지기도 하고 그대로이기도 하다. 지금 쓰는 출루율은 어느 쪽이든 떨어진다.

찾아보니 한때는 메이저리그에서도 양대 리그가 출루율을 서로 다르게 계산했다. 1979년 아메리칸리그에 출루율을 공식 기록으로 도입하는 데 참여한 피트 팔머는 리키처럼 희생플라이를 분모에서 뺐다. 그런데 1984년 내셔널리그에서 출루율을 발표할 때는 희생플라이를 넣었다. 지금 우리가 쓰는 건 내셔널리그 쪽 계산법이다.[^palmer-obp]

### 둘째 항 장타로 얻은 추가 루타

단타든 홈런이든 출루율에서 이미 한 번씩 쳐 줬으니, 이번에는 장타로 얻은 추가 루타만 따져 보자. 뮤지얼이 안타 200개로 얻은 361루타를 가지고 장타율(SLG, Slugging Percentage)과 순장타율(ISO, Isolated Power)을 나란히 구해 봤다.[^musial]

$$
\begin{equation}
\begin{aligned}
\text{장타율} &= \frac{\text{루타}}{\text{타수}} = \frac{361}{593} \approx .609 \\
\text{순장타율} &= \text{장타율}-\text{타율} \\
&= \frac{361-200}{593} \approx .272
\end{aligned}
\label{eq:장타율}
\end{equation}
$$

장타율이 .609라니 열 번 쳐서 여섯 번은 장타를 쳤다는 얘기 같지만, 안타를 다 합쳐 봐야 타율이 .337이다. 장타율은 타수당 평균 루타 수다.

리키는 순장타율과 팀 득점의 상관이 다른 두 항보다 약해서 순장타율에 ¾을 곱했다고 설명했다.[^rickey] [^fair-catambay] 그런데 이렇게 출루율에 장타력을 더한 식을 보니 어디서 많이 본 것 같지 않나?

$$
\begin{equation}
\begin{aligned}
\text{리키의 앞 두 항} &= \mathrm{OBA} + \tfrac{3}{4}\,\mathrm{ISO}\\
\mathrm{OPS} &= \mathrm{OBP} + \mathrm{SLG}
\end{aligned}
\label{eq:리키와OPS}
\end{equation}
$$

### 셋째 항 출루가 득점으로 이어진 비율

뮤지얼이 아무리 자주 1루에 나가도 뒤에서 불러들여 줄 타자가 있어야 홈에 들어올 수 있다. 그래서 마지막 항은 팀 기록으로 계산한다. 리키는 팀 득점을 안타와 볼넷, 사구의 합으로 나누고 이를 *clutch*라고 불렀다.[^rickey]

이렇게 출루를 100번 셀 때마다 1953년 브루클린 다저스는 약 43점, 세인트루이스 브라운스는 약 30점을 냈다.[^rickey] 그런데 식을 다시 보니 좀 이상하다. 팀의 득점 능력을 평가하는 식에 이미 그 팀이 낸 점수가 들어가 있다.

## 타율이 5리 차이인데 출루율은 한 할 넘게 차이가 난다

올해 KBO에서 타율이 비슷한 타자끼리 골라 보면 출루율은 얼마나 차이가 날까? 2026년 정규시즌에 400타석 이상 들어선 타자 중에서 타율 차이가 .005 이내인 두 명씩을 짝지어 봤다. 그중 출루율이 가장 많이 벌어진 두 사람이 KT의 고릴라 안현민과 KIA의 박재현이었다.[^ahn] [^park]

여기에 키움으로 돌아온 교수님 서건창을 한 명 더 넣었다. 박재현과 서건창은 둘 다 주로 1번을 쳤는데, 둘이 공격을 시작하는 방법이 꽤 달랐다.[^seo] [^park-interview] [^seo-leadoff]

| 2026 KBO 정규시즌 | 안현민 (KT) | 박재현 (KIA) | 서건창 (키움) |
| --- | ---: | ---: | ---: |
| 타석 | 417 | 556 | 450 |
| 타수 | 326 | 515 | 386 |
| 안타 | 97 | 151 | 119 |
| 2루타 | 22 | 22 | 13 |
| 3루타 | 2 | 6 | 5 |
| 홈런 | 14 | 19 | 3 |
| 볼넷(고의4구 포함) | 64 | 29 | 47 |
| 몸에 맞는 공 | 23 | 1 | 9 |
| 희생번트 | 0 | 10 | 7 |
| 희생플라이 | 4 | 1 | 1 |
| 루타 | 165 | 242 | 151 |
| **타율** | **.298** | **.293** | **.308** |
| **출루율** | **.441** | **.332** | **.395** |
| **장타율** | **.506** | **.470** | **.391** |

안현민이 박재현보다 타석에 139번 덜 들어섰는데 볼넷은 오히려 35개나 더 골랐다. 몸에 맞는 공까지 합치면 87개 대 30개다. 안현민 하면 아무래도 힘부터 생각나는데, 정작 본인은 스트라이크존 끝에 걸친 공이라도 강하게 치기 어려우면 삼진을 감수하고 보낼 때가 있다고 한다.[^ahn-interview] 안현민의 기록을 리키의 식에 한번 넣어 보자.

$$
\begin{equation}
\begin{aligned}
&\frac{97+64+23}{326+64+23}+\frac{3}{4}\times\frac{165-97}{326}\\
&\qquad\approx .6020
\end{aligned}
\label{eq:안현민}
\end{equation}
$$

희생플라이 4개가 분모에서 빠지니 안현민의 출루율이 .441에서 .446으로 올랐다. 박재현과 서건창도 같은 식으로 계산해 봤다. 표의 각 항과 합계는 따로 반올림했다.

| 리키의 앞 두 항 | 안현민 | 박재현 | 서건창 |
| --- | ---: | ---: | ---: |
| 출루율(OBA) | .4455 | .3321 | .3959 |
| 순장타율에 ¾을 곱한 값 | .1564 | .1325 | .0622 |
| **합계** | **.6020** | **.4646** | **.4581** |

셋 중에 타율이 제일 높은 서건창이 맨 아래에 있다. **서건창은 박재현보다 출루율이 6푼 넘게 높은데도 어디서 따라잡힌 걸까?**

박재현은 안타 151개 가운데 홈런이 19개다. 홈런으로만 추가 루타가 57개다. 서건창은 2루타와 3루타, 홈런을 다 합쳐도 추가 루타가 32개다. 타수로 나누고 ¾을 곱해도 박재현이 둘째 항에서 .0703 앞선다. 출루율에서 뒤진 .0638을 만회하고도 .0065가 남는다.

1번 타자한테 일단 좀 나가 달라고 하면 서건창 쪽이겠다. 그런데 1회초부터 선두 타자 홈런으로 한 점을 내고 시작하는 것도 꽤 매력적이지 않나. 타율만 봤을 때는 안현민이 얼마나 자주 걸어 나갔는지도, 박재현이 어떻게 서건창을 따라잡았는지도 알 수 없었다.

## 열 팀의 공격에서 수비를 빼 봤더니

개인한테는 두 항만 썼지만 팀이라면 셋째 항까지 다 쓸 수 있다. 이번엔 2026년 KBO 열 팀의 기록을 식 $$\eqref{eq:리키}$$에 넣어 봤다. 야수 수비는 계산법을 몰라서 뺐다. 수비 쪽에 남은 건 투수 기록이다.[^kbo-team-batting] [^kbo-team-pitching]

공격에서 수비를 뺀 값이 큰 순서대로 줄을 세웠다. 맨 오른쪽은 이 순위에서 정규시즌 순위를 뺀 값이다. 가령 삼성은 계산으로 3위, 실제로 2위라서 +1이다. 각 열은 반올림하기 전의 값으로 계산했다.[^kbo-regular-standings]

| 팀 | 공격 | 수비 | 공격-수비 | 정규시즌 순위 | 순위 차이 |
| --- | ---: | ---: | ---: | ---: | ---: |
| KT | 0.8569 | 0.6545 | 0.2024 | 1위 | 0 |
| KIA | 0.8676 | 0.6686 | 0.1989 | 3위 | −1 |
| 삼성 | 0.8610 | 0.6704 | 0.1906 | 2위 | +1 |
| 두산 | 0.8016 | 0.6306 | 0.1709 | 5위 | −1 |
| 한화 | 0.8761 | 0.7337 | 0.1424 | 9위 | −4 |
| LG | 0.8279 | 0.7040 | 0.1239 | 4위 | +2 |
| NC | 0.8190 | 0.7034 | 0.1156 | 8위 | −1 |
| 롯데 | 0.7960 | 0.6953 | 0.1007 | 7위 | +1 |
| SSG | 0.8200 | 0.7295 | 0.0905 | 6위 | +3 |
| 키움 | 0.7319 | 0.7364 | −0.0046 | 10위 | 0 |

상위 세 팀은 KIA와 삼성의 순서만 바뀌었다. 눈에 띄는 건 한화다. 계산으로는 한화가 5위, LG가 6위인데 정규시즌에선 LG가 4위, 한화가 9위다.[^kbo-regular-schedule]

그럼 한화가 네 계단이나 내려간 게 아까 빼놓은 야수 수비 탓일까? 수비 범위가 좁아서 내준 안타는 이미 투수의 피안타에 들어가 있다. 게다가 똑같이 열 점을 내도 하루에 몰아 쳤느냐, 사흘에 나눠 쳤느냐에 따라 이긴 경기 수가 달라진다. 순위표만 보고 한화 야수들이 네 계단을 까먹었다고 하기엔 좀 억울하겠다.

## 참고문헌

[^rules]: KBO·대한야구소프트볼협회. [《2026 공식야구규칙》.](https://www.scribd.com/document/1051560122/2026-%EC%95%BC%EA%B5%AC%EA%B7%9C%EC%B9%99) 9.02, 9.16, 9.21.
[^roth]: McCue, A. [“Allan Roth.”](https://sabr.org/bioproj/person/allan-roth/) SABR BioProject.
[^rickey]: Rickey, B. [“Goodby to Some Old Baseball Ideas.”](https://cybermetric.blogspot.com/2026/06/goodby-to-some-old-baseball-ideas.html) *LIFE*, 1954년 8월 2일. Cybermetric 전재본.
[^fair-catambay]: Fair, R. C., & Catambay, D. [*Branch Rickey’s Equation Fifty Years Later*.](https://cowles.yale.edu/sites/default/files/2022-08/d1529.pdf#page=4) Cowles Foundation Discussion Paper No. 1529, 2007년 1월 개정판, 2절.
[^musial]: MLB. [스탠 뮤지얼의 1953년 타격 기록.](https://www.mlb.com/player/stan-musial-119602)
[^maclean]: MacLean, W. [“A Quick History of Offensive Baseball Statistics: Which Is Top of the Pops?”](https://sabr.org/journal/article/a-quick-history-of-offensive-baseball-statistics-which-is-top-of-the-pops/) *Baseball Research Journal*, 2025년 가을호.
[^ahn]: KBO 기록실. [안현민의 2026년 타격 기록.](https://www.koreabaseball.com/Record/Player/HitterDetail/Basic.aspx?playerId=52001)
[^park]: KBO 기록실. [박재현의 2026년 타격 기록.](https://www.koreabaseball.com/Record/Player/HitterDetail/Basic.aspx?playerId=55636)
[^seo]: KBO 기록실. [서건창의 2026년 타격 기록.](https://www.koreabaseball.com/Record/Player/HitterDetail/Basic.aspx?playerId=78168)
[^ahn-interview]: 권혁준. ['괴물 신인왕' 위용 되찾는 KT 안현민…"아직 부족해, 장타 더 나와야"](https://www.news1.kr/amp/sports/baseball/6280102) 뉴스1, 2026년 9월 4일.
[^park-interview]: 광주일보. [KIA 박재현의 성장통 “저, 1번 타자로 잘하고 있죠?”](https://v.daum.net/v/20260605085724280) 2026년 6월 5일.
[^seo-leadoff]: 스포츠경향. [타선·불펜이 살아나자 번트 댈 여유가 생겼다…낯설지만 날 선 키움의 ‘스몰볼’](https://sports.khan.co.kr/article/202608110200006/amp) 2026년 8월 11일.
[^kbo-team-batting]: KBO 기록실. [2026년 정규시즌 팀 타격 기록.](https://www.koreabaseball.com/Record/Team/Hitter/BasicOld.aspx)
[^kbo-team-pitching]: KBO 기록실. [2026년 정규시즌 팀 투수 기록.](https://www.koreabaseball.com/Record/Team/Pitcher/Basic1.aspx) [피타율 및 상대 타석 기록.](https://www.koreabaseball.com/Record/Team/Pitcher/Basic2.aspx)
[^kbo-regular-standings]: KBO. [2026년 정규시즌 팀 승패와 승률.](https://eng.koreabaseball.com/Standings/TeamStandings.aspx)
[^kbo-regular-schedule]: KBO. [2026년 정규시즌 경기일정·결과.](https://www.koreabaseball.com/Schedule/Schedule.aspx)
[^palmer-obp]: 피트 팔머, [〈Why OPS Works〉](https://sabr.org/journal/article/why-ops-works/), 《Baseball Research Journal》 2019년 가을호. 팔머의 회고에 따르면 1987년에 나온 《The Sporting News Baseball Guide》에 1986년 시즌 출루율이 처음 실렸을 때 내셔널리그의 계산법을 썼다. 내셔널리그가 희생플라이를 넣기로 한 이유까지는 이 글에 나오지 않는다.
