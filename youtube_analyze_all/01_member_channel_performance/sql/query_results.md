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
|    1 | 아카네 리제  | UNIVERSE | 391000 | 477138           |
|    2 | 아야츠노 유니 | EVERYS   | 379000 | 215963           |
|    3 | 시라유키 히나 | UNIVERSE | 337000 | 199502           |
|    4 | 아오쿠모 린  | CLICHE   | 311000 | 309389           |
|    5 | 아라하시 타비 | UNIVERSE | 283000 | 257949           |
|    6 | 텐코 시부키  | CLICHE   | 251000 | 323127           |
|    7 | 유즈하 리코  | CLICHE   | 248000 | 307490           |
|    8 | 하나코 나나  | CLICHE   | 232000 | 346983           |
|    9 | 토키노 메리  | ABYSS    | 216000 |      1.19088e+06 |
|   10 | 네네코 마시로 | UNIVERSE | 203000 | 159847           |
|   11 | 사키하네 후야 | EVERYS   | 158000 | 138776           |
|   12 | 시즈키 토아  | ABYSS    | 111000 | 847631           |
|   13 | 코가네 랑   | ABYSS    | 109000 | 489502           |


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
| 시즈키 토아  | 111000 | 847631           |      763.6 |
| 토키노 메리  | 216000 |      1.19088e+06 |      551.3 |
| 코가네 랑   | 109000 | 489502           |      449.1 |
| 하나코 나나  | 232000 | 346983           |      149.6 |
| 텐코 시부키  | 251000 | 323127           |      128.7 |
| 유즈하 리코  | 248000 | 307490           |      124   |
| 아카네 리제  | 391000 | 477138           |      122   |
| 아오쿠모 린  | 311000 | 309389           |       99.5 |
| 아라하시 타비 | 283000 | 257949           |       91.1 |
| 사키하네 후야 | 158000 | 138776           |       87.8 |
| 네네코 마시로 | 203000 | 159847           |       78.7 |
| 시라유키 히나 | 337000 | 199502           |       59.2 |
| 아야츠노 유니 | 379000 | 215963           |       57   |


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
| UNIVERSE |    4 |  303500 |  273608 |        2.59 |
| EVERYS   |    2 |  268500 |  177369 |        2.69 |
| CLICHE   |    4 |  260500 |  321747 |        2.26 |
| ABYSS    |    3 |  145333 |  842669 |        4.02 |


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
| 코가네 랑   |      5.27 |       5    |
| 시즈키 토아  |      3.46 |       3.25 |
| 사키하네 후야 |      3.45 |       3.32 |
| 토키노 메리  |      3.33 |       3.13 |
| 네네코 마시로 |      2.82 |       2.67 |
| 유즈하 리코  |      2.66 |       2.56 |
| 시라유키 히나 |      2.63 |       2.5  |
| 아라하시 타비 |      2.55 |       2.45 |
| 아카네 리제  |      2.37 |       2.3  |
| 하나코 나나  |      2.2  |       2.12 |
| 텐코 시부키  |      2.14 |       2.08 |
| 아오쿠모 린  |      2.04 |       1.95 |
| 아야츠노 유니 |      1.93 |       1.82 |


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
| 텐코 시부키  |    5.28 |         30 |
| 유즈하 리코  |    5.12 |         38 |
| 아라하시 타비 |    4.97 |         24 |
| 하나코 나나  |    4.64 |         34 |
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
| 토키노 메리  | 도쿄 테디베어 [東京テディベア l Neru] / 토키노 메리 (Tokino Mary) Cover      | 5859676 |
| 아카네 리제  | 로스트원의 호곡 [ロストワンの号哭 / Neru]ㅣ아카네 리제(Akane Lize) 【COVER】      | 3409360 |
| 시즈키 토아  | 제육감 [第六感 l Reol] / 시즈키 토아(Shizuki Toa) Cover               | 2800868 |
| 코가네 랑   | 호랑풍류가 [나와 호랑이님 OST] / 코가네 랑 (Cogane Rang) Cover            | 1860272 |
| 하나코 나나  | 오늘이 무슨 날이죠? #animation #shorts                             | 1689315 |
| 아오쿠모 린  | 불가행력 [不可幸力 / Vaundy ] / 아오쿠모 린 (Aokumo Rin) Cover          | 1547560 |
| 네네코 마시로 | 콧치노 켄토 - 네, 기꺼이 [はいよろこんで / こっちのけんと]ㅣ네네코 마시로 x 텐코 시부키 Cover | 1263982 |
| 텐코 시부키  | 혁명도중 [革命道中 / アイナ・ジ・エンド] / 텐코 시부키 (Tenko Shibuki) cover     | 1157712 |
| 유즈하 리코  | 귀신 말고 유령 #vtuber #shorts #스텔라이브 #리코 #용사툰 #히요리 #하핫          |  990910 |
| 시라유키 히나 | 타상연화『打上花火』[DAOKO × 요네즈켄시] | 시라유키 히나 x 아오쿠모 린 Cover 스       |  777650 |
| 아야츠노 유니 | L을 가져가~ 크림 치즈 허니 #스텔라이브 #유니 #stellive #shorts              |  764467 |
| 아라하시 타비 | 내 아내에게 친구들을 소개해봤습니다 【스다주밸리】                                |  549770 |
| 사키하네 후야 | 이 도배 탬플릿은 어쩌다 유행하는 걸까? #shorts #vtuber                     |  310095 |

