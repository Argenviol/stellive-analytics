# 분석 쿼리 실행 결과

`sql/stellive.db`(SQLite)에 대해 `analysis_queries.sql`을 실행한 결과입니다.

## 구독자 상위 랭킹

```sql
SELECT rank_subs AS 순위, name_ko AS 멤버, unit AS 유닛,
       subscribers AS 구독자, recent_avg_views AS 최근평균조회수
FROM channel_metrics ORDER BY subscribers DESC;
```

|   순위 | 멤버      | 유닛       |    구독자 |          최근평균조회수 |
|-----:|:--------|:---------|-------:|-----------------:|
|    1 | 아카네 리제  | UNIVERSE | 392000 | 484535           |
|    2 | 아야츠노 유니 | EVERYS   | 380000 | 217069           |
|    3 | 시라유키 히나 | UNIVERSE | 337000 | 195840           |
|    4 | 아오쿠모 린  | CLICHE   | 312000 | 310018           |
|    5 | 아라하시 타비 | UNIVERSE | 284000 | 258434           |
|    6 | 텐코 시부키  | CLICHE   | 251000 | 326008           |
|    7 | 유즈하 리코  | CLICHE   | 248000 | 309001           |
|    8 | 하나코 나나  | CLICHE   | 232000 | 347858           |
|    9 | 토키노 메리  | ABYSS    | 217000 |      1.20587e+06 |
|   10 | 네네코 마시로 | UNIVERSE | 204000 | 159745           |
|   11 | 사키하네 후야 | EVERYS   | 158000 | 139936           |
|   12 | 시즈키 토아  | ABYSS    | 111000 | 857334           |
|   13 | 코가네 랑   | ABYSS    | 109000 | 493139           |


## 도달 효율(평균조회수/구독자) 상위

```sql
SELECT name_ko AS 멤버, subscribers AS 구독자,
       recent_avg_views AS 평균조회수,
       ROUND(reach_ratio*100,1) AS 도달효율_pct
FROM channel_metrics WHERE role='talent'
ORDER BY reach_ratio DESC;
```

| 멤버      |    구독자 |            평균조회수 |   도달효율_pct |
|:--------|-------:|-----------------:|-----------:|
| 시즈키 토아  | 111000 | 857334           |      772.4 |
| 토키노 메리  | 217000 |      1.20587e+06 |      555.7 |
| 코가네 랑   | 109000 | 493139           |      452.4 |
| 하나코 나나  | 232000 | 347858           |      149.9 |
| 텐코 시부키  | 251000 | 326008           |      129.9 |
| 유즈하 리코  | 248000 | 309001           |      124.6 |
| 아카네 리제  | 392000 | 484535           |      123.6 |
| 아오쿠모 린  | 312000 | 310018           |       99.4 |
| 아라하시 타비 | 284000 | 258434           |       91   |
| 사키하네 후야 | 158000 | 139936           |       88.6 |
| 네네코 마시로 | 204000 | 159745           |       78.3 |
| 시라유키 히나 | 337000 | 195840           |       58.1 |
| 아야츠노 유니 | 380000 | 217069           |       57.1 |


## 유닛별 요약

```sql
SELECT unit AS 유닛, COUNT(*) AS 인원,
       CAST(AVG(subscribers) AS INT) AS 평균구독자,
       CAST(AVG(recent_avg_views) AS INT) AS 평균조회수,
       ROUND(AVG(recent_avg_engagement_rate)*100,2) AS 평균참여율_pct
FROM channel_metrics WHERE role='talent'
GROUP BY unit ORDER BY 평균구독자 DESC;
```

| 유닛       |   인원 |   평균구독자 |   평균조회수 |   평균참여율_pct |
|:---------|-----:|--------:|--------:|------------:|
| UNIVERSE |    4 |  304250 |  274638 |        2.61 |
| EVERYS   |    2 |  269000 |  178502 |        2.67 |
| CLICHE   |    4 |  260750 |  323221 |        2.32 |
| ABYSS    |    3 |  145666 |  852115 |        3.99 |


## 참여율 상위

```sql
SELECT name_ko AS 멤버,
       ROUND(recent_avg_engagement_rate*100,2) AS 참여율_pct,
       ROUND(recent_avg_like_rate*100,2) AS 좋아요율_pct
FROM channel_metrics WHERE role='talent'
ORDER BY recent_avg_engagement_rate DESC;
```

| 멤버      |   참여율_pct |   좋아요율_pct |
|:--------|----------:|-----------:|
| 코가네 랑   |      5.21 |       4.95 |
| 시즈키 토아  |      3.44 |       3.24 |
| 사키하네 후야 |      3.42 |       3.29 |
| 토키노 메리  |      3.31 |       3.12 |
| 네네코 마시로 |      2.79 |       2.64 |
| 아라하시 타비 |      2.67 |       2.55 |
| 유즈하 리코  |      2.65 |       2.56 |
| 시라유키 히나 |      2.6  |       2.47 |
| 아카네 리제  |      2.4  |       2.33 |
| 하나코 나나  |      2.36 |       2.28 |
| 텐코 시부키  |      2.22 |       2.15 |
| 아오쿠모 린  |      2.04 |       1.95 |
| 아야츠노 유니 |      1.92 |       1.81 |


## 업로드 빈도 상위

```sql
SELECT name_ko AS 멤버, uploads_per_week AS 주간업로드,
       ROUND(shorts_share*100,0) AS 쇼츠비중_pct
FROM channel_metrics WHERE role='talent'
ORDER BY uploads_per_week DESC;
```

| 멤버      |   주간업로드 |   쇼츠비중_pct |
|:--------|--------:|-----------:|
| 아카네 리제  |    5.28 |         40 |
| 텐코 시부키  |    5.2  |         32 |
| 유즈하 리코  |    5.12 |         38 |
| 아라하시 타비 |    4.9  |         24 |
| 하나코 나나  |    4.57 |         34 |
| 시라유키 히나 |    4.08 |         28 |
| 아오쿠모 린  |    3.94 |         14 |
| 사키하네 후야 |    3.54 |         16 |
| 아야츠노 유니 |    3.21 |         12 |
| 네네코 마시로 |    2.4  |          6 |
| 토키노 메리  |    0.89 |         14 |
| 시즈키 토아  |    0.65 |          0 |
| 코가네 랑   |    0.56 |         40 |


## 멤버별 최고 조회수 영상

```sql
SELECT m.name_ko AS 멤버, v.title AS 영상, v.views AS 조회수
FROM videos v
JOIN (SELECT channel_id, MAX(views) AS mx FROM videos GROUP BY channel_id) t
  ON v.channel_id=t.channel_id AND v.views=t.mx
JOIN channel_metrics m ON m.channel_id=v.channel_id
ORDER BY v.views DESC;
```

| 멤버      | 영상                                                         |     조회수 |
|:--------|:-----------------------------------------------------------|--------:|
| 토키노 메리  | 도쿄 테디베어 [東京テディベア l Neru] / 토키노 메리 (Tokino Mary) Cover      | 5918628 |
| 아카네 리제  | 로스트원의 호곡 [ロストワンの号哭 / Neru]ㅣ아카네 리제(Akane Lize) 【COVER】      | 3513818 |
| 시즈키 토아  | 제육감 [第六感 l Reol] / 시즈키 토아(Shizuki Toa) Cover               | 2826076 |
| 코가네 랑   | 호랑풍류가 [나와 호랑이님 OST] / 코가네 랑 (Cogane Rang) Cover            | 1870581 |
| 하나코 나나  | 오늘이 무슨 날이죠? #animation #shorts                             | 1699849 |
| 아오쿠모 린  | 불가행력 [不可幸力 / Vaundy ] / 아오쿠모 린 (Aokumo Rin) Cover          | 1561400 |
| 네네코 마시로 | 콧치노 켄토 - 네, 기꺼이 [はいよろこんで / こっちのけんと]ㅣ네네코 마시로 x 텐코 시부키 Cover | 1268310 |
| 텐코 시부키  | 혁명도중 [革命道中 / アイナ・ジ・エンド] / 텐코 시부키 (Tenko Shibuki) cover     | 1170951 |
| 유즈하 리코  | 귀신 말고 유령 #vtuber #shorts #스텔라이브 #리코 #용사툰 #히요리 #하핫          |  996186 |
| 시라유키 히나 | 타상연화『打上花火』[DAOKO × 요네즈켄시] | 시라유키 히나 x 아오쿠모 린 Cover 스       |  784996 |
| 아야츠노 유니 | L을 가져가~ 크림 치즈 허니 #스텔라이브 #유니 #stellive #shorts              |  766326 |
| 아라하시 타비 | 내 아내에게 친구들을 소개해봤습니다 【스다주밸리】                                |  550824 |
| 사키하네 후야 | 이 도배 탬플릿은 어쩌다 유행하는 걸까? #shorts #vtuber                     |  310747 |

