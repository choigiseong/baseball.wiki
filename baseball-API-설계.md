# postman 
https://documenter.getpostman.com/view/15264844/TzRNEpcQ

# API 설계
## 1. 메인 페이지 팀 조회 API

| 구분 | 요청 메서드 |  URL  |
| :---------: | :---------: | :---: |
|     메인 페이지     |     GET     | /api/intro|


### Response 포맷
```json
{
    "teams" : [
        {
            "name" : "두산"
        },
        {
            "name" : "기아"
        },
        {
            "name" : "넥센"
        },
        {
            "name" : "삼성"
        },
        {
            "name" : "KT"
        },
        {
            "name" : "SSG"
        }
    ]
}
```

## 2 팀 선택 API
| 구분 | 요청 메서드 |  URL  |
| :---------: | :---------: | :---: |
|     home 팀 선택     |     POST     | /api/games/type-home |
|     away 팀 선택     |     POST     | /api/games/type-away |

### Request 포맷

```json
{
    "player" : "두산",
    "opponent" : "기아"
}
```

### Response 포맷
```json
{
    "game_id" : 1,
    "user" :{
        "team_name" : "두산",
        "players" : [
            {
                "id" : 1,
                "name" : "양의지",
                "type" : "투수"
            },
            {
                "id" : 2,
                "name" : "유희관",
                "type" : "타자"
            },
            {
                "id" : 3,
                "name" : "메시",
                "type" : "타자"
            }
        ]
    },
    "opponent" : {
        "team_name" : "기아",
        "players" : [
            {
                "id" : 4,
                "name" : "호날두",
                "type" : "투수"
            },
            {
                "id" : 5,
                "name" : "추신수",
                "type" : "타자"
            },
            {
                "id" : 6,
                "name" : "추성훈",
                "type" : "타자"
            }
        ]
    }
}
```

## 3. 선수 아웃,안타 시 API

| 구분 | 요청 메서드 |  URL  |
| :---------: | :---------: | :---: |
|     선수 아웃,안타 이벤트     |     PUT     | /api/players/:player_id/record|

### Request 포맷

```json
{
    "record" : "hits" //hits, out
}
```

### Response 포맷
* 성공시 200 상태코드로 응답이 온다.
* 실패시 200 외의 상태코드로 응답이 온다. (ex 400, 403, ...)


## 4. 팀 득점 시 API

| 구분 | 요청 메서드 |  URL  |
| :---------: | :---------: | :---: |
|     팀 득점 시     |     POST     | /api/games/:game_id/points |

### Request 포맷

```json
{
    "team_name" : "두산",
    "round" : 1, //인덱스로 사용
    "point" : 0
}
```

### Response 포맷
* 성공시 200 상태코드로 응답이 온다.
* 실패시 200 외의 상태코드로 응답이 온다. (ex 400, 403, ...)



## 5. 상세 점수 팝업 API
| 구분 | 요청 메서드 |  URL  |
| :---------: | :---------: | :---: |
|     상세 점수 팝업     |     GET     | /api/games/:game_id/points |


### Response 포맷
```json
{
    "user" :{
        "team_name" : "두산",
        "point" : [
             1,0,0,0
        ]
    },
    "opponent" : {
        "team_name" : "기아",
        "point" : [
                1,2,2
        ]
    }
}
```


## 6. 선수 명단 팝업 API
| 구분 | 요청 메서드 |  URL  |
| :---------: | :---------: | :---: |
|     선수 명단 팝업     |     GET     | /api/games/:game_id/players |


### Response 포맷
```json
{
    "user" :{
        "team_name" : "두산",
        "players" : [
            {
                "id" : 1,
                "name" : "양의지",
                "at_bat" : 1,
                "hits" : 1,
                "out" : 0,
                "average" : 1.000
            },
            {
                "id" : 2,
                "name" : "유희관",
                "at_bat" : 1,
                "hits" : 1,
                "out" : 0,
                "average" : 1.000
            },
            {
                "id" : 3,
                "name" : "메시",
                "at_bat" : 1,
                "hits" : 1,
                "out" : 0,
                "average" : 1.000
            }
        ]
    },
    "opponent" : {
        "team_name" : "기아",
        "players" : [
            {
                "id" : 4,
                "name" : "호날두",
                "at_bat" : 1,
                "hits" : 1,
                "out" : 0,
                "average" : 1.000
            },
            {
                "id" : 5,
                "name" : "추신수",
                "at_bat" : 1,
                "hits" : 1,
                "out" : 0,
                "average" : 1.000
            },
            {
                "id" : 6,
                "name" : "추성훈",
                "at_bat" : 1,
                "hits" : 1,
                "out" : 0,
                "average" : 1.000
            }
        ]
    }
}
```

