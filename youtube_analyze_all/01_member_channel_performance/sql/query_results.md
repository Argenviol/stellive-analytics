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
|    1 | 아카네 리제  | UNIVERSE | 387000 | 462038           |
|    2 | 아야츠노 유니 | EVERYS   | 379000 | 200946           |
|    3 | 시라유키 히나 | UNIVERSE | 336000 | 196172           |
|    4 | 아오쿠모 린  | CLICHE   | 310000 | 286700           |
|    5 | 아라하시 타비 | UNIVERSE | 283000 | 247206           |
|    6 | 텐코 시부키  | CLICHE   | 250000 | 315632           |
|    7 | 유즈하 리코  | CLICHE   | 247000 | 296081           |
|    8 | 하나코 나나  | CLICHE   | 231000 | 320704           |
|    9 | 토키노 메리  | ABYSS    | 212000 |      1.21292e+06 |
|   10 | 네네코 마시로 | UNIVERSE | 203000 | 156143           |
|   11 | 사키하네 후야 | EVERYS   | 157000 | 145310           |
|   12 | 시즈키 토아  | ABYSS    | 110000 | 773996           |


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
| 시즈키 토아  | 110000 | 773996           |      703.6 |
| 토키노 메리  | 212000 |      1.21292e+06 |      572.1 |
| 하나코 나나  | 231000 | 320704           |      138.8 |
| 텐코 시부키  | 250000 | 315632           |      126.3 |
| 유즈하 리코  | 247000 | 296081           |      119.9 |
| 아카네 리제  | 387000 | 462038           |      119.4 |
| 사키하네 후야 | 157000 | 145310           |       92.6 |
| 아오쿠모 린  | 310000 | 286700           |       92.5 |
| 아라하시 타비 | 283000 | 247206           |       87.4 |
| 네네코 마시로 | 203000 | 156143           |       76.9 |
| 시라유키 히나 | 336000 | 196172           |       58.4 |
| 아야츠노 유니 | 379000 | 200946           |       53   |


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
| UNIVERSE |    4 |  302250 |  265389 |        2.71 |
| EVERYS   |    2 |  268000 |  173127 |        2.77 |
| CLICHE   |    4 |  259500 |  304779 |        2.39 |
| ABYSS    |    2 |  161000 |  993457 |        3.63 |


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
| 시즈키 토아  |      3.63 |       3.41 |
| 토키노 메리  |      3.63 |       3.42 |
| 사키하네 후야 |      3.27 |       3.15 |
| 네네코 마시로 |      3    |       2.84 |
| 유즈하 리코  |      2.78 |       2.69 |
| 시라유키 히나 |      2.76 |       2.62 |
| 아라하시 타비 |      2.62 |       2.51 |
| 하나코 나나  |      2.52 |       2.41 |
| 아카네 리제  |      2.47 |       2.4  |
| 아야츠노 유니 |      2.27 |       2.11 |
| 텐코 시부키  |      2.16 |       2.1  |
| 아오쿠모 린  |      2.1  |       2    |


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
| 아카네 리제  |    5.28 |         40 |
| 유즈하 리코  |    5.12 |         40 |
| 하나코 나나  |    5.04 |         36 |
| 아라하시 타비 |    4.9  |         20 |
| 시라유키 히나 |    4.29 |         32 |
| 아오쿠모 린  |    3.99 |         14 |
| 사키하네 후야 |    3.65 |         16 |
| 아야츠노 유니 |    3.04 |         10 |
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
| 토키노 메리  | 도쿄 테디베어 [東京テディベア l Neru] / 토키노 메리 (Tokino Mary) Cover      | 5456939 |
| 아카네 리제  | 로스트원의 호곡 [ロストワンの号哭 / Neru]ㅣ아카네 리제(Akane Lize) 【COVER】      | 2837246 |
| 시즈키 토아  | 제육감 [第六感 l Reol] / 시즈키 토아(Shizuki Toa) Cover               | 2625273 |
| 하나코 나나  | 오늘이 무슨 날이죠? #animation #shorts                             | 1604326 |
| 아오쿠모 린  | 불가행력 [不可幸力 / Vaundy ] / 아오쿠모 린 (Aokumo Rin) Cover          | 1455165 |
| 네네코 마시로 | 콧치노 켄토 - 네, 기꺼이 [はいよろこんで / こっちのけんと]ㅣ네네코 마시로 x 텐코 시부키 Cover | 1235552 |
| 텐코 시부키  | (소리주의) 붘몽가입니다 #vtuber #shorts #치이카와 #ちいかわ                  | 1116155 |
| 유즈하 리코  | 귀신 말고 유령 #vtuber #shorts #스텔라이브 #리코 #용사툰 #히요리 #하핫          |  936934 |
| 아야츠노 유니 | L을 가져가~ 크림 치즈 허니 #스텔라이브 #유니 #stellive #shorts              |  744891 |
| 시라유키 히나 | 타상연화『打上花火』[DAOKO × 요네즈켄시] | 시라유키 히나 x 아오쿠모 린 Cover 스       |  723400 |
| 사키하네 후야 | 푸른 산호초(青い珊瑚礁) - 松田 聖子 l 사키하네 후야(Sakihane Huya) Cover       |  690679 |
| 아라하시 타비 | 내 아내에게 친구들을 소개해봤습니다 【스다주밸리】                                |  540797 |

