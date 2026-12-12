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
|    1 | 아카네 리제  | UNIVERSE | 393000 | 487352           |
|    2 | 아야츠노 유니 | EVERYS   | 380000 | 217824           |
|    3 | 시라유키 히나 | UNIVERSE | 337000 | 196212           |
|    4 | 아오쿠모 린  | CLICHE   | 312000 | 313264           |
|    5 | 아라하시 타비 | UNIVERSE | 284000 | 263565           |
|    6 | 텐코 시부키  | CLICHE   | 251000 | 322869           |
|    7 | 유즈하 리코  | CLICHE   | 249000 | 308056           |
|    8 | 하나코 나나  | CLICHE   | 233000 | 333565           |
|    9 | 토키노 메리  | ABYSS    | 218000 |      1.23056e+06 |
|   10 | 네네코 마시로 | UNIVERSE | 204000 | 160257           |
|   11 | 사키하네 후야 | EVERYS   | 158000 | 137688           |
|   12 | 시즈키 토아  | ABYSS    | 112000 | 874205           |
|   13 | 코가네 랑   | ABYSS    | 110000 | 405929           |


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
| 시즈키 토아  | 112000 | 874205           |      780.5 |
| 토키노 메리  | 218000 |      1.23056e+06 |      564.5 |
| 코가네 랑   | 110000 | 405929           |      369   |
| 하나코 나나  | 233000 | 333565           |      143.2 |
| 텐코 시부키  | 251000 | 322869           |      128.6 |
| 아카네 리제  | 393000 | 487352           |      124   |
| 유즈하 리코  | 249000 | 308056           |      123.7 |
| 아오쿠모 린  | 312000 | 313264           |      100.4 |
| 아라하시 타비 | 284000 | 263565           |       92.8 |
| 사키하네 후야 | 158000 | 137688           |       87.1 |
| 네네코 마시로 | 204000 | 160257           |       78.6 |
| 시라유키 히나 | 337000 | 196212           |       58.2 |
| 아야츠노 유니 | 380000 | 217824           |       57.3 |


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
| UNIVERSE |    4 |  304500 |  276846 |        2.58 |
| EVERYS   |    2 |  269000 |  177755 |        2.73 |
| CLICHE   |    4 |  261250 |  319438 |        2.31 |
| ABYSS    |    3 |  146666 |  836897 |        3.87 |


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
| 코가네 랑   |      4.9  |       4.66 |
| 시즈키 토아  |      3.42 |       3.21 |
| 사키하네 후야 |      3.37 |       3.25 |
| 토키노 메리  |      3.29 |       3.09 |
| 네네코 마시로 |      2.81 |       2.66 |
| 유즈하 리코  |      2.65 |       2.56 |
| 시라유키 히나 |      2.62 |       2.49 |
| 아카네 리제  |      2.45 |       2.38 |
| 아라하시 타비 |      2.42 |       2.33 |
| 텐코 시부키  |      2.32 |       2.24 |
| 하나코 나나  |      2.27 |       2.19 |
| 아야츠노 유니 |      2.08 |       1.96 |
| 아오쿠모 린  |      2.02 |       1.93 |


## 업로드 빈도 상위

```sql
SELECT name_ko AS 멤버, uploads_per_week AS 주간업로드,
       ROUND(shorts_share*100,0) AS 쇼츠비중_pct
FROM channel_metrics WHERE role='talent'
ORDER BY uploads_per_week DESC;
```

| 멤버      |   주간업로드 |   쇼츠비중_pct |
|:--------|--------:|-----------:|
| 텐코 시부키  |    5.36 |         32 |
| 아카네 리제  |    5.2  |         40 |
| 아라하시 타비 |    4.9  |         24 |
| 유즈하 리코  |    4.7  |         38 |
| 하나코 나나  |    4.57 |         32 |
| 시라유키 히나 |    4.34 |         28 |
| 아오쿠모 린  |    3.99 |         14 |
| 사키하네 후야 |    3.5  |         16 |
| 아야츠노 유니 |    3.24 |         12 |
| 네네코 마시로 |    2.45 |          6 |
| 토키노 메리  |    0.89 |         14 |
| 코가네 랑   |    0.75 |         43 |
| 시즈키 토아  |    0.65 |          0 |


## 멤버별 최고 조회수 영상

```sql
SELECT m.name_ko AS 멤버, v.title AS 영상, v.views AS 조회수
FROM videos v
JOIN (SELECT channel_id, MAX(views) AS mx FROM videos GROUP BY channel_id) t
  ON v.channel_id=t.channel_id AND v.views=t.mx
JOIN channel_metrics m ON m.channel_id=v.channel_id
ORDER BY v.views DESC;
```

| 멤버      | 영상                                                                        |     조회수 |
|:--------|:--------------------------------------------------------------------------|--------:|
| 토키노 메리  | 도쿄 테디베어 [東京テディベア l Neru] / 토키노 메리 (Tokino Mary) Cover                     | 6017789 |
| 아카네 리제  | 로스트원의 호곡 [ロストワンの号哭 / Neru]ㅣ아카네 리제(Akane Lize) 【COVER】                     | 3694643 |
| 시즈키 토아  | 제육감 [第六感 l Reol] / 시즈키 토아(Shizuki Toa) Cover                              | 2869041 |
| 코가네 랑   | 호랑풍류가 [나와 호랑이님 OST] / 코가네 랑 (Cogane Rang) Cover                           | 1888280 |
| 하나코 나나  | 오늘이 무슨 날이죠? #animation #shorts                                            | 1710596 |
| 아오쿠모 린  | 불가행력 [不可幸力 / Vaundy ] / 아오쿠모 린 (Aokumo Rin) Cover                         | 1583381 |
| 네네코 마시로 | 콧치노 켄토 - 네, 기꺼이 [はいよろこんで / こっちのけんと]ㅣ네네코 마시로 x 텐코 시부키 Cover                | 1275485 |
| 텐코 시부키  | 혁명도중 [革命道中 / アイナ・ジ・エンド] / 텐코 시부키 (Tenko Shibuki) cover                    | 1193294 |
| 유즈하 리코  | 귀신 말고 유령 #vtuber #shorts #스텔라이브 #리코 #용사툰 #히요리 #하핫                         | 1004905 |
| 시라유키 히나 | 타상연화『打上花火』[DAOKO × 요네즈켄시] | 시라유키 히나 x 아오쿠모 린 Cover 스                      |  796446 |
| 아야츠노 유니 | 오버라이드 「オーバーライド / 吉田夜世」 - 아야츠노 유니 Cover                                    |  772874 |
| 아라하시 타비 | 이 멤버로 회식하고 왔습니다 (w. 달콤레나, 티뭉)                                             |  553600 |
| 사키하네 후야 | "유니야." #삐질게챌린지 #bbijilgechallenge #스텔라이브 #ステライブ #후야 #sakihanehuya #vtuber |  312813 |

