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
|    1 | 아카네 리제  | UNIVERSE | 386000 | 466929           |
|    2 | 아야츠노 유니 | EVERYS   | 379000 | 200068           |
|    3 | 시라유키 히나 | UNIVERSE | 336000 | 193786           |
|    4 | 아오쿠모 린  | CLICHE   | 309000 | 281780           |
|    5 | 아라하시 타비 | UNIVERSE | 282000 | 246555           |
|    6 | 텐코 시부키  | CLICHE   | 250000 | 312081           |
|    7 | 유즈하 리코  | CLICHE   | 246000 | 291502           |
|    8 | 하나코 나나  | CLICHE   | 231000 | 321456           |
|    9 | 토키노 메리  | ABYSS    | 210000 |      1.14954e+06 |
|   10 | 네네코 마시로 | UNIVERSE | 202000 | 155079           |
|   11 | 사키하네 후야 | EVERYS   | 157000 | 143454           |
|   12 | 시즈키 토아  | ABYSS    | 109000 | 757170           |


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
| 시즈키 토아  | 109000 | 757170           |      694.7 |
| 토키노 메리  | 210000 |      1.14954e+06 |      547.4 |
| 하나코 나나  | 231000 | 321456           |      139.2 |
| 텐코 시부키  | 250000 | 312081           |      124.8 |
| 아카네 리제  | 386000 | 466929           |      121   |
| 유즈하 리코  | 246000 | 291502           |      118.5 |
| 사키하네 후야 | 157000 | 143454           |       91.4 |
| 아오쿠모 린  | 309000 | 281780           |       91.2 |
| 아라하시 타비 | 282000 | 246555           |       87.4 |
| 네네코 마시로 | 202000 | 155079           |       76.8 |
| 시라유키 히나 | 336000 | 193786           |       57.7 |
| 아야츠노 유니 | 379000 | 200068           |       52.8 |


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
| UNIVERSE |    4 |  301500 |  265587 |        2.62 |
| EVERYS   |    2 |  268000 |  171760 |        2.7  |
| CLICHE   |    4 |  259000 |  301705 |        2.35 |
| ABYSS    |    2 |  159500 |  953355 |        3.8  |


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
| 토키노 메리  |      3.92 |       3.68 |
| 시즈키 토아  |      3.68 |       3.45 |
| 사키하네 후야 |      3.37 |       3.25 |
| 네네코 마시로 |      3.01 |       2.85 |
| 시라유키 히나 |      2.77 |       2.63 |
| 유즈하 리코  |      2.77 |       2.68 |
| 아카네 리제  |      2.36 |       2.29 |
| 하나코 나나  |      2.35 |       2.27 |
| 아라하시 타비 |      2.33 |       2.23 |
| 텐코 시부키  |      2.17 |       2.11 |
| 아오쿠모 린  |      2.13 |       2.03 |
| 아야츠노 유니 |      2.04 |       1.92 |


## 업로드 빈도 상위

```sql
SELECT name_ko AS 멤버, uploads_per_week AS 주간업로드,
       ROUND(shorts_share*100,0) AS 쇼츠비중_pct
FROM channel_metrics WHERE role='talent'
ORDER BY uploads_per_week DESC;
```

| 멤버      |   주간업로드 |   쇼츠비중_pct |
|:--------|--------:|-----------:|
| 텐코 시부키  |    5.44 |         32 |
| 아카네 리제  |    5.36 |         40 |
| 하나코 나나  |    5.28 |         36 |
| 유즈하 리코  |    5.2  |         42 |
| 아라하시 타비 |    4.7  |         18 |
| 시라유키 히나 |    4.29 |         32 |
| 아오쿠모 린  |    3.99 |         14 |
| 사키하네 후야 |    3.69 |         16 |
| 아야츠노 유니 |    3.01 |         10 |
| 네네코 마시로 |    2.4  |          8 |
| 토키노 메리  |    0.81 |         17 |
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
| 토키노 메리  | 도쿄 테디베어 [東京テディベア l Neru] / 토키노 메리 (Tokino Mary) Cover      | 5375764 |
| 아카네 리제  | 로스트원의 호곡 [ロストワンの号哭 / Neru]ㅣ아카네 리제(Akane Lize) 【COVER】      | 2737643 |
| 시즈키 토아  | 제육감 [第六感 l Reol] / 시즈키 토아(Shizuki Toa) Cover               | 2590778 |
| 하나코 나나  | 오늘이 무슨 날이죠? #animation #shorts                             | 1579304 |
| 아오쿠모 린  | 불가행력 [不可幸力 / Vaundy ] / 아오쿠모 린 (Aokumo Rin) Cover          | 1437482 |
| 네네코 마시로 | 콧치노 켄토 - 네, 기꺼이 [はいよろこんで / こっちのけんと]ㅣ네네코 마시로 x 텐코 시부키 Cover | 1230278 |
| 텐코 시부키  | (소리주의) 붘몽가입니다 #vtuber #shorts #치이카와 #ちいかわ                  | 1113970 |
| 유즈하 리코  | 귀신 말고 유령 #vtuber #shorts #스텔라이브 #리코 #용사툰 #히요리 #하핫          |  924243 |
| 아야츠노 유니 | L을 가져가~ 크림 치즈 허니 #스텔라이브 #유니 #stellive #shorts              |  741300 |
| 시라유키 히나 | 타상연화『打上花火』[DAOKO × 요네즈켄시] | 시라유키 히나 x 아오쿠모 린 Cover 스       |  712265 |
| 사키하네 후야 | 푸른 산호초(青い珊瑚礁) - 松田 聖子 l 사키하네 후야(Sakihane Huya) Cover       |  686022 |
| 아라하시 타비 | 내 아내에게 친구들을 소개해봤습니다 【스다주밸리】                                |  538519 |

