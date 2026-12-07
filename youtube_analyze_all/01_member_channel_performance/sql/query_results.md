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
|    1 | 아카네 리제  | UNIVERSE | 389000 | 471703           |
|    2 | 아야츠노 유니 | EVERYS   | 379000 | 212697           |
|    3 | 시라유키 히나 | UNIVERSE | 337000 | 196849           |
|    4 | 아오쿠모 린  | CLICHE   | 311000 | 304571           |
|    5 | 아라하시 타비 | UNIVERSE | 283000 | 255055           |
|    6 | 텐코 시부키  | CLICHE   | 251000 | 322172           |
|    7 | 유즈하 리코  | CLICHE   | 248000 | 304262           |
|    8 | 하나코 나나  | CLICHE   | 232000 | 341618           |
|    9 | 토키노 메리  | ABYSS    | 215000 |      1.16138e+06 |
|   10 | 네네코 마시로 | UNIVERSE | 203000 | 158390           |
|   11 | 사키하네 후야 | EVERYS   | 158000 | 149884           |
|   12 | 시즈키 토아  | ABYSS    | 111000 | 829827           |
|   13 | 코가네 랑   | ABYSS    | 109000 | 483439           |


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
| 시즈키 토아  | 111000 | 829827           |      747.6 |
| 토키노 메리  | 215000 |      1.16138e+06 |      540.2 |
| 코가네 랑   | 109000 | 483439           |      443.5 |
| 하나코 나나  | 232000 | 341618           |      147.2 |
| 텐코 시부키  | 251000 | 322172           |      128.4 |
| 유즈하 리코  | 248000 | 304262           |      122.7 |
| 아카네 리제  | 389000 | 471703           |      121.3 |
| 아오쿠모 린  | 311000 | 304571           |       97.9 |
| 사키하네 후야 | 158000 | 149884           |       94.9 |
| 아라하시 타비 | 283000 | 255055           |       90.1 |
| 네네코 마시로 | 203000 | 158390           |       78   |
| 시라유키 히나 | 337000 | 196849           |       58.4 |
| 아야츠노 유니 | 379000 | 212697           |       56.1 |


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
| UNIVERSE |    4 |  303000 |  270499 |        2.59 |
| EVERYS   |    2 |  268500 |  181290 |        2.79 |
| CLICHE   |    4 |  260500 |  318155 |        2.27 |
| ABYSS    |    3 |  145000 |  824883 |        4.07 |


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
| 코가네 랑   |      5.35 |       5.08 |
| 사키하네 후야 |      3.64 |       3.49 |
| 시즈키 토아  |      3.49 |       3.28 |
| 토키노 메리  |      3.37 |       3.17 |
| 네네코 마시로 |      2.83 |       2.68 |
| 유즈하 리코  |      2.67 |       2.58 |
| 시라유키 히나 |      2.65 |       2.51 |
| 아라하시 타비 |      2.5  |       2.4  |
| 아카네 리제  |      2.37 |       2.31 |
| 하나코 나나  |      2.22 |       2.15 |
| 텐코 시부키  |      2.14 |       2.08 |
| 아오쿠모 린  |      2.05 |       1.96 |
| 아야츠노 유니 |      1.94 |       1.83 |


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
| 아라하시 타비 |    4.97 |         22 |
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
| 토키노 메리  | 도쿄 테디베어 [東京テディベア l Neru] / 토키노 메리 (Tokino Mary) Cover      | 5750137 |
| 아카네 리제  | 로스트원의 호곡 [ロストワンの号哭 / Neru]ㅣ아카네 리제(Akane Lize) 【COVER】      | 3245559 |
| 시즈키 토아  | 제육감 [第六感 l Reol] / 시즈키 토아(Shizuki Toa) Cover               | 2754435 |
| 코가네 랑   | 호랑풍류가 [나와 호랑이님 OST] / 코가네 랑 (Cogane Rang) Cover            | 1842709 |
| 하나코 나나  | 오늘이 무슨 날이죠? #animation #shorts                             | 1670558 |
| 아오쿠모 린  | 불가행력 [不可幸力 / Vaundy ] / 아오쿠모 린 (Aokumo Rin) Cover          | 1522242 |
| 네네코 마시로 | 콧치노 켄토 - 네, 기꺼이 [はいよろこんで / こっちのけんと]ㅣ네네코 마시로 x 텐코 시부키 Cover | 1256657 |
| 텐코 시부키  | 혁명도중 [革命道中 / アイナ・ジ・エンド] / 텐코 시부키 (Tenko Shibuki) cover     | 1133857 |
| 유즈하 리코  | 귀신 말고 유령 #vtuber #shorts #스텔라이브 #리코 #용사툰 #히요리 #하핫          |  979564 |
| 시라유키 히나 | 타상연화『打上花火』[DAOKO × 요네즈켄시] | 시라유키 히나 x 아오쿠모 린 Cover 스       |  764430 |
| 아야츠노 유니 | L을 가져가~ 크림 치즈 허니 #스텔라이브 #유니 #stellive #shorts              |  761004 |
| 사키하네 후야 | 푸른 산호초(青い珊瑚礁) - 松田 聖子 l 사키하네 후야(Sakihane Huya) Cover       |  709482 |
| 아라하시 타비 | 내 아내에게 친구들을 소개해봤습니다 【스다주밸리】                                |  548241 |

