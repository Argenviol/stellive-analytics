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
|    1 | 아카네 리제  | UNIVERSE | 386000 | 465811           |
|    2 | 아야츠노 유니 | EVERYS   | 378000 | 198202           |
|    3 | 시라유키 히나 | UNIVERSE | 336000 | 195928           |
|    4 | 아오쿠모 린  | CLICHE   | 309000 | 279589           |
|    5 | 아라하시 타비 | UNIVERSE | 282000 | 249701           |
|    6 | 텐코 시부키  | CLICHE   | 249000 | 311827           |
|    7 | 유즈하 리코  | CLICHE   | 246000 | 286450           |
|    8 | 하나코 나나  | CLICHE   | 230000 | 318723           |
|    9 | 토키노 메리  | ABYSS    | 208000 |      1.28377e+06 |
|   10 | 네네코 마시로 | UNIVERSE | 202000 | 153678           |
|   11 | 사키하네 후야 | EVERYS   | 156000 | 142599           |
|   12 | 시즈키 토아  | ABYSS    | 109000 | 742182           |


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
| 시즈키 토아  | 109000 | 742182           |      680.9 |
| 토키노 메리  | 208000 |      1.28377e+06 |      617.2 |
| 하나코 나나  | 230000 | 318723           |      138.6 |
| 텐코 시부키  | 249000 | 311827           |      125.2 |
| 아카네 리제  | 386000 | 465811           |      120.7 |
| 유즈하 리코  | 246000 | 286450           |      116.4 |
| 사키하네 후야 | 156000 | 142599           |       91.4 |
| 아오쿠모 린  | 309000 | 279589           |       90.5 |
| 아라하시 타비 | 282000 | 249701           |       88.5 |
| 네네코 마시로 | 202000 | 153678           |       76.1 |
| 시라유키 히나 | 336000 | 195928           |       58.3 |
| 아야츠노 유니 | 378000 | 198202           |       52.4 |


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
| UNIVERSE |    4 |  301500 |  266279 |        2.62 |
| EVERYS   |    2 |  267000 |  170400 |        2.72 |
| CLICHE   |    4 |  258500 |  299147 |        2.36 |
| ABYSS    |    2 |  158500 | 1012974 |        3.64 |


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
| 시즈키 토아  |      3.75 |       3.51 |
| 토키노 메리  |      3.52 |       3.31 |
| 사키하네 후야 |      3.38 |       3.26 |
| 네네코 마시로 |      3.02 |       2.86 |
| 시라유키 히나 |      2.76 |       2.62 |
| 유즈하 리코  |      2.72 |       2.63 |
| 하나코 나나  |      2.36 |       2.28 |
| 아카네 리제  |      2.36 |       2.29 |
| 아라하시 타비 |      2.32 |       2.23 |
| 텐코 시부키  |      2.2  |       2.13 |
| 아오쿠모 린  |      2.17 |       2.07 |
| 아야츠노 유니 |      2.05 |       1.93 |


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
| 유즈하 리코  |    5.12 |         40 |
| 아라하시 타비 |    4.83 |         18 |
| 시라유키 히나 |    4.23 |         32 |
| 아오쿠모 린  |    3.9  |         14 |
| 사키하네 후야 |    3.69 |         16 |
| 아야츠노 유니 |    2.98 |         10 |
| 네네코 마시로 |    2.4  |          8 |
| 토키노 메리  |    0.74 |         20 |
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
| 토키노 메리  | 도쿄 테디베어 [東京テディベア l Neru] / 토키노 메리 (Tokino Mary) Cover      | 5319698 |
| 아카네 리제  | 로스트원의 호곡 [ロストワンの号哭 / Neru]ㅣ아카네 리제(Akane Lize) 【COVER】      | 2669102 |
| 시즈키 토아  | 제육감 [第六感 l Reol] / 시즈키 토아(Shizuki Toa) Cover               | 2565924 |
| 하나코 나나  | 오늘이 무슨 날이죠? #animation #shorts                             | 1561166 |
| 아오쿠모 린  | 불가행력 [不可幸力 / Vaundy ] / 아오쿠모 린 (Aokumo Rin) Cover          | 1425878 |
| 네네코 마시로 | 콧치노 켄토 - 네, 기꺼이 [はいよろこんで / こっちのけんと]ㅣ네네코 마시로 x 텐코 시부키 Cover | 1226356 |
| 텐코 시부키  | (소리주의) 붘몽가입니다 #vtuber #shorts #치이카와 #ちいかわ                  | 1111955 |
| 유즈하 리코  | 귀신 말고 유령 #vtuber #shorts #스텔라이브 #리코 #용사툰 #히요리 #하핫          |  910855 |
| 아야츠노 유니 | L을 가져가~ 크림 치즈 허니 #스텔라이브 #유니 #stellive #shorts              |  737912 |
| 시라유키 히나 | 타상연화『打上花火』[DAOKO × 요네즈켄시] | 시라유키 히나 x 아오쿠모 린 Cover 스       |  704188 |
| 사키하네 후야 | 푸른 산호초(青い珊瑚礁) - 松田 聖子 l 사키하네 후야(Sakihane Huya) Cover       |  682733 |
| 아라하시 타비 | 내 아내에게 친구들을 소개해봤습니다 【스다주밸리】                                |  536259 |

