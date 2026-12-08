# 분석 쿼리 실행 결과

`sql/stellive.db`(SQLite)에 대해 `analysis_queries.sql`을 실행한 결과입니다.

## 구독자 상위 랭킹

```sql
SELECT rank_subs AS 순위, name_ko AS 멤버, unit AS 유닛,
       subscribers AS 구독자, recent_avg_views AS 최근평균조회수
FROM channel_metrics ORDER BY subscribers DESC;
```

|   순위 | 멤버      | 유닛       |    구독자 |         최근평균조회수 |
|-----:|:--------|:---------|-------:|----------------:|
|    1 | 아카네 리제  | UNIVERSE | 390000 | 471011          |
|    2 | 아야츠노 유니 | EVERYS   | 379000 | 214948          |
|    3 | 시라유키 히나 | UNIVERSE | 337000 | 198633          |
|    4 | 아오쿠모 린  | CLICHE   | 311000 | 307584          |
|    5 | 아라하시 타비 | UNIVERSE | 283000 | 258096          |
|    6 | 텐코 시부키  | CLICHE   | 251000 | 324699          |
|    7 | 유즈하 리코  | CLICHE   | 248000 | 306229          |
|    8 | 하나코 나나  | CLICHE   | 232000 | 344296          |
|    9 | 토키노 메리  | ABYSS    | 216000 |      1.1787e+06 |
|   10 | 네네코 마시로 | UNIVERSE | 203000 | 159324          |
|   11 | 사키하네 후야 | EVERYS   | 158000 | 151566          |
|   12 | 시즈키 토아  | ABYSS    | 111000 | 840164          |
|   13 | 코가네 랑   | ABYSS    | 109000 | 486953          |


## 도달 효율(평균조회수/구독자) 상위

```sql
SELECT name_ko AS 멤버, subscribers AS 구독자,
       recent_avg_views AS 평균조회수,
       ROUND(reach_ratio*100,1) AS 도달효율_pct
FROM channel_metrics WHERE role='talent'
ORDER BY reach_ratio DESC;
```

| 멤버      |    구독자 |           평균조회수 |   도달효율_pct |
|:--------|-------:|----------------:|-----------:|
| 시즈키 토아  | 111000 | 840164          |      756.9 |
| 토키노 메리  | 216000 |      1.1787e+06 |      545.7 |
| 코가네 랑   | 109000 | 486953          |      446.7 |
| 하나코 나나  | 232000 | 344296          |      148.4 |
| 텐코 시부키  | 251000 | 324699          |      129.4 |
| 유즈하 리코  | 248000 | 306229          |      123.5 |
| 아카네 리제  | 390000 | 471011          |      120.8 |
| 아오쿠모 린  | 311000 | 307584          |       98.9 |
| 사키하네 후야 | 158000 | 151566          |       95.9 |
| 아라하시 타비 | 283000 | 258096          |       91.2 |
| 네네코 마시로 | 203000 | 159324          |       78.5 |
| 시라유키 히나 | 337000 | 198633          |       58.9 |
| 아야츠노 유니 | 379000 | 214948          |       56.7 |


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
| UNIVERSE |    4 |  303250 |  271766 |        2.63 |
| EVERYS   |    2 |  268500 |  183257 |        2.69 |
| CLICHE   |    4 |  260500 |  320701 |        2.26 |
| ABYSS    |    3 |  145333 |  835272 |        4.04 |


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
| 코가네 랑   |      5.3  |       5.03 |
| 시즈키 토아  |      3.48 |       3.27 |
| 사키하네 후야 |      3.46 |       3.33 |
| 토키노 메리  |      3.35 |       3.15 |
| 네네코 마시로 |      2.82 |       2.67 |
| 유즈하 리코  |      2.66 |       2.57 |
| 시라유키 히나 |      2.63 |       2.5  |
| 아라하시 타비 |      2.55 |       2.45 |
| 아카네 리제  |      2.52 |       2.44 |
| 하나코 나나  |      2.22 |       2.14 |
| 텐코 시부키  |      2.13 |       2.07 |
| 아오쿠모 린  |      2.04 |       1.95 |
| 아야츠노 유니 |      1.93 |       1.83 |


## 업로드 빈도 상위

```sql
SELECT name_ko AS 멤버, uploads_per_week AS 주간업로드,
       ROUND(shorts_share*100,0) AS 쇼츠비중_pct
FROM channel_metrics WHERE role='talent'
ORDER BY uploads_per_week DESC;
```

| 멤버      |   주간업로드 |   쇼츠비중_pct |
|:--------|--------:|-----------:|
| 텐코 시부키  |    5.36 |         30 |
| 아카네 리제  |    5.28 |         40 |
| 유즈하 리코  |    5.12 |         38 |
| 아라하시 타비 |    5.04 |         24 |
| 하나코 나나  |    4.83 |         34 |
| 시라유키 히나 |    4.18 |         30 |
| 아오쿠모 린  |    3.99 |         14 |
| 사키하네 후야 |    3.54 |         16 |
| 아야츠노 유니 |    3.21 |         12 |
| 네네코 마시로 |    2.33 |          6 |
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
| 토키노 메리  | 도쿄 테디베어 [東京テディベア l Neru] / 토키노 메리 (Tokino Mary) Cover      | 5812845 |
| 아카네 리제  | 로스트원의 호곡 [ロストワンの号哭 / Neru]ㅣ아카네 리제(Akane Lize) 【COVER】      | 3333888 |
| 시즈키 토아  | 제육감 [第六感 l Reol] / 시즈키 토아(Shizuki Toa) Cover               | 2781247 |
| 코가네 랑   | 호랑풍류가 [나와 호랑이님 OST] / 코가네 랑 (Cogane Rang) Cover            | 1852665 |
| 하나코 나나  | 오늘이 무슨 날이죠? #animation #shorts                             | 1681825 |
| 아오쿠모 린  | 불가행력 [不可幸力 / Vaundy ] / 아오쿠모 린 (Aokumo Rin) Cover          | 1536789 |
| 네네코 마시로 | 콧치노 켄토 - 네, 기꺼이 [はいよろこんで / こっちのけんと]ㅣ네네코 마시로 x 텐코 시부키 Cover | 1260909 |
| 텐코 시부키  | 혁명도중 [革命道中 / アイナ・ジ・エンド] / 텐코 시부키 (Tenko Shibuki) cover     | 1147817 |
| 유즈하 리코  | 귀신 말고 유령 #vtuber #shorts #스텔라이브 #리코 #용사툰 #히요리 #하핫          |  986526 |
| 시라유키 히나 | 타상연화『打上花火』[DAOKO × 요네즈켄시] | 시라유키 히나 x 아오쿠모 린 Cover 스       |  772317 |
| 아야츠노 유니 | L을 가져가~ 크림 치즈 허니 #스텔라이브 #유니 #stellive #shorts              |  762884 |
| 사키하네 후야 | 푸른 산호초(青い珊瑚礁) - 松田 聖子 l 사키하네 후야(Sakihane Huya) Cover       |  713938 |
| 아라하시 타비 | 내 아내에게 친구들을 소개해봤습니다 【스다주밸리】                                |  549182 |

