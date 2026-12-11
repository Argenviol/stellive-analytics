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
|    1 | 아카네 리제  | UNIVERSE | 392000 | 488911           |
|    2 | 아야츠노 유니 | EVERYS   | 380000 | 218193           |
|    3 | 시라유키 히나 | UNIVERSE | 337000 | 194854           |
|    4 | 아오쿠모 린  | CLICHE   | 312000 | 309326           |
|    5 | 아라하시 타비 | UNIVERSE | 284000 | 261899           |
|    6 | 텐코 시부키  | CLICHE   | 251000 | 325711           |
|    7 | 유즈하 리코  | CLICHE   | 249000 | 306428           |
|    8 | 하나코 나나  | CLICHE   | 233000 | 345062           |
|    9 | 토키노 메리  | ABYSS    | 217000 |      1.21899e+06 |
|   10 | 네네코 마시로 | UNIVERSE | 204000 | 160715           |
|   11 | 사키하네 후야 | EVERYS   | 158000 | 135152           |
|   12 | 시즈키 토아  | ABYSS    | 111000 | 866285           |
|   13 | 코가네 랑   | ABYSS    | 110000 | 388045           |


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
| 시즈키 토아  | 111000 | 866285           |      780.4 |
| 토키노 메리  | 217000 |      1.21899e+06 |      561.7 |
| 코가네 랑   | 110000 | 388045           |      352.8 |
| 하나코 나나  | 233000 | 345062           |      148.1 |
| 텐코 시부키  | 251000 | 325711           |      129.8 |
| 아카네 리제  | 392000 | 488911           |      124.7 |
| 유즈하 리코  | 249000 | 306428           |      123.1 |
| 아오쿠모 린  | 312000 | 309326           |       99.1 |
| 아라하시 타비 | 284000 | 261899           |       92.2 |
| 사키하네 후야 | 158000 | 135152           |       85.5 |
| 네네코 마시로 | 204000 | 160715           |       78.8 |
| 시라유키 히나 | 337000 | 194854           |       57.8 |
| 아야츠노 유니 | 380000 | 218193           |       57.4 |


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
| UNIVERSE |    4 |  304250 |  276594 |        2.59 |
| EVERYS   |    2 |  269000 |  176672 |        2.75 |
| CLICHE   |    4 |  261250 |  321631 |        2.4  |
| ABYSS    |    3 |  146000 |  824438 |        4.81 |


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
| 코가네 랑   |      7.7  |       7.02 |
| 사키하네 후야 |      3.6  |       3.45 |
| 시즈키 토아  |      3.43 |       3.23 |
| 토키노 메리  |      3.3  |       3.1  |
| 유즈하 리코  |      2.83 |       2.72 |
| 네네코 마시로 |      2.78 |       2.63 |
| 시라유키 히나 |      2.73 |       2.6  |
| 아라하시 타비 |      2.43 |       2.34 |
| 아카네 리제  |      2.42 |       2.35 |
| 하나코 나나  |      2.38 |       2.29 |
| 텐코 시부키  |      2.21 |       2.15 |
| 아오쿠모 린  |      2.18 |       2.08 |
| 아야츠노 유니 |      1.91 |       1.81 |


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
| 텐코 시부키  |    5.28 |         32 |
| 아라하시 타비 |    4.9  |         24 |
| 유즈하 리코  |    4.64 |         38 |
| 하나코 나나  |    4.57 |         34 |
| 시라유키 히나 |    4.18 |         30 |
| 아오쿠모 린  |    3.99 |         14 |
| 사키하네 후야 |    3.5  |         16 |
| 아야츠노 유니 |    3.21 |         12 |
| 네네코 마시로 |    2.4  |          6 |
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

| 멤버      | 영상                                                         |     조회수 |
|:--------|:-----------------------------------------------------------|--------:|
| 토키노 메리  | 도쿄 테디베어 [東京テディベア l Neru] / 토키노 메리 (Tokino Mary) Cover      | 5970977 |
| 아카네 리제  | 로스트원의 호곡 [ロストワンの号哭 / Neru]ㅣ아카네 리제(Akane Lize) 【COVER】      | 3607276 |
| 시즈키 토아  | 제육감 [第六感 l Reol] / 시즈키 토아(Shizuki Toa) Cover               | 2848865 |
| 코가네 랑   | 호랑풍류가 [나와 호랑이님 OST] / 코가네 랑 (Cogane Rang) Cover            | 1880026 |
| 하나코 나나  | 오늘이 무슨 날이죠? #animation #shorts                             | 1705425 |
| 아오쿠모 린  | 불가행력 [不可幸力 / Vaundy ] / 아오쿠모 린 (Aokumo Rin) Cover          | 1572842 |
| 네네코 마시로 | 콧치노 켄토 - 네, 기꺼이 [はいよろこんで / こっちのけんと]ㅣ네네코 마시로 x 텐코 시부키 Cover | 1271877 |
| 텐코 시부키  | 혁명도중 [革命道中 / アイナ・ジ・エンド] / 텐코 시부키 (Tenko Shibuki) cover     | 1182807 |
| 유즈하 리코  | 귀신 말고 유령 #vtuber #shorts #스텔라이브 #리코 #용사툰 #히요리 #하핫          |  999697 |
| 시라유키 히나 | 타상연화『打上花火』[DAOKO × 요네즈켄시] | 시라유키 히나 x 아오쿠모 린 Cover 스       |  791037 |
| 아야츠노 유니 | 오버라이드 「オーバーライド / 吉田夜世」 - 아야츠노 유니 Cover                     |  768172 |
| 아라하시 타비 | 내 아내에게 친구들을 소개해봤습니다 【스다주밸리】                                |  551614 |
| 사키하네 후야 | 이 도배 탬플릿은 어쩌다 유행하는 걸까? #shorts #vtuber                     |  311276 |

