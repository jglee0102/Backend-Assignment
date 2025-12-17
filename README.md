# {2025-12-17} - {이정기}님

## 과제 안내

안녕하세요! 지원자님.
제출해주시는 과제는 지원자님의 개발 역량과 고민의 흔적을 확인하기 위한 소중한 자료입니다.
`과제_제출.md` 파일에 구현하신 내용과 그 과정에서 하신 고민들을 자유롭게 기술해 주세요.

작성해 주신 내용은 코드 리뷰와 면접 진행 시 중요한 참고 자료로 활용됩니다.
아래 내용을 포함하여 작성해 주시면 저희가 지원자님의 코드를 이해하는 데 큰 도움이 됩니다.

### 1. 프로젝트 실행 방법

- 과제를 실행하기 위해 필요한 환경 설정이나 명령어 등을 적어주세요.

### 2. 코드 및 구조 개요

- 프로젝트의 패키지 구조와 각 모듈의 역할에 대해 간단히 설명해 주세요.
- 특정 아키텍처나 디자인 패턴을 적용했다면 그 이유도 함께 적어주시면 좋습니다.

### 3. 데이터베이스 스키마 (ERD 혹은 DDL)

- 설계하신 데이터베이스 스키마를 ERD 이미지나 DDL 문으로 첨부해 주세요.
- 테이블 간의 관계나 인덱스 설정 등에 대한 설명이 있다면 더욱 좋습니다.

### 4. 문제 선별 로직 상세 설명

- 이번 과제의 핵심인 '학습지 생성을 위한 문제 선별 로직'을 어떻게 구현하셨는지 설명해 주세요.
- 요구사항을 만족시키기 위해 고려했던 점, 트레이드오프, 알고리즘 등을 기술해 주시면 됩니다.

### 5. 기타 (선택 사항)

- 과제를 진행하면서 마주쳤던 기술적인 어려움이나 해결 과정
- 아쉽게 구현하지 못한 부분이나 개선하고 싶은 점
- 사용한 라이브러리나 기술 스택 선정 이유

## 제공 데이터

- 개발에 필요한 기본적인 데이터를 제공합니다. 필요할 경우 추가 테이블과 데이터를 생성해주세요.
- 과제를 위해 가상으로 생성된 데이터이며 실제 데이터가 아닙니다.

```mermaid
---
title: 유형 / 문제
---
erDiagram
    concept {
        long id pk
        string name "유형명"
        boolean deleted "삭제 여부"
        timestamp created_at "생성일"
        timestamp updated_at "수정일"
    }
    problem {
        long id pk
        string problem_text "문제"
        string problem_image_uri "문제 이미지 URI"
        string answer "정답"
        int level "난이도"
        long concept_id "유형 ID"
        boolean deleted "삭제 여부"
        timestamp created_at "생성일"
        timestamp updated_at "수정일"
    }
    concept ||--o{ problem : ""
```

- 데이터
    - [concepts](./concepts.csv)
    - [problems](./problems.csv)

## 비기능적 요구 사항

- 데이터베이스는 h2를 사용해서 개발해주세요.
- 서버 호스트는 localhost(127.0.0.1), 서버 포트는 8080으로 설정해주세요.
- 다른 사람이 읽기 좋은 코드로 개발해주세요.
- 개발 언어는 [Java](https://www.java.com/), [Kotlin](https://kotlinlang.org/) 중 하나를 사용해서 개발해주세요.
- Spring Boot를 사용해서 개발해주세요.
    - [Spring Boot 3.x](https://spring.io/projects/spring-boot) 이상 버전을 사용해서 개발해주세요.

## 기능 요구사항

### 예외 처리

- 잘못된 요청이거나 오류가 발생했을 경우 다음과 같은 형태의 Response Body를 내려줍니다.
- 상태코드는 요구사항에 따르며, 필요한 경우 적절한 코드를 사용합니다.

```json
{
  "code": "BAD_REQUEST",
  "errorCode": "REQUIRED_PARAMETER_MISSING",
  "message": "필수 파라미터가 없습니다."
}
```

### 유형 목록 조회: `GET /concepts`

- 유형 목록을 조회 합니다.

#### Response Body

- 200 OK

  ```json
  {
    "concepts": [
      {
        "id": 1,
        "name": "유형명",
        "createdAt": "2025-11-26T18:10:43.123Z",
        "updatedAt": "2025-11-26T18:10:43.123Z"
      }
    ]
  }
  ```

  | 파라미터             | 타입   | 설명      |
    | -------------------- | ------ | --------- |
  | concepts             | array  | 유형 목록 |
  | concepts[].id        | long   | 유형 ID   |
  | concepts[].name      | string | 유형명    |
  | concepts[].createdAt | string | 생성일    |
  | concepts[].updatedAt | string | 수정일    |

### 문제 목록 조회: `GET /problems`

- 문제 목록을 조회 합니다.
- 페이징 처리 되어야 합니다.
- 유형 ID가 주어졌을 경우 해당 개념의 문제만 조회 합니다.

#### Request Parameter

| 파라미터  | 타입 | 필수 여부 | 설명        | 조건                    |
| --------- | ---- | --------- | ----------- | ----------------------- |
| page      | int  | true      | 페이지      | 0부터 시작해야 합니다.  |
| size      | int  | true      | 페이지 크기 | 10 ~ 100 이어야 합니다. |
| conceptId | long | false     | 유형 ID     |                         |

#### Response Body

- 200 OK

  ```json
  {
    "contents": {
      "problems": [
        {
          "id": 1,
          "problemText": "문제",
          "problemImageUri": "문제 이미지 URI",
          "answer": "정답",
          "level": 1,
          "concept": {
            "id": 1,
            "name": "유형명",
            "createdAt": "2025-11-26T18:10:43.123Z",
            "updatedAt": "2025-11-26T18:10:43.123Z"
          },
          "createdAt": "2025-11-26T18:10:43.123Z",
          "updatedAt": "2025-11-26T18:10:43.123Z"
        }
      ]
    },
    "size": 30,
    "number": 0,
    "first": true,
    "last": true
  }
  ```

  | 파라미터                              | 타입    | 설명               |
    | ------------------------------------- | ------- | ------------------ |
  | contents                              | object  | 데이터             |
  | contents.problems                     | array   | 문제 목록          |
  | contents.problems[].id                | long    | 문제 ID            |
  | contents.problems[].problemText       | string  | 문제               |
  | contents.problems[].problemImageUri   | string  | 문제 이미지 URI    |
  | contents.problems[].answer            | string  | 정답               |
  | contents.problems[].level             | int     | 난이도             |
  | contents.problems[].concept.id        | long    | 유형 ID            |
  | contents.problems[].concept.name      | string  | 유형명             |
  | contents.problems[].concept.createdAt | string  | 생성일             |
  | contents.problems[].concept.updatedAt | string  | 수정일             |
  | contents.problems[].createdAt         | string  | 생성일             |
  | contents.problems[].updatedAt         | string  | 수정일             |
  | size                                  | int     | 페이지 크기        |
  | number                                | int     | 페이지             |
  | first                                 | boolean | 첫 페이지 여부     |
  | last                                  | boolean | 마지막 페이지 여부 |

#### 유의 사항

- 무한 페이지네이션 처리 되어야 하며 페이지네이션 처리에 필요한 정보는 Response Body에 포함되어야 합니다. 필요할 경우 추가 파라미터를 사용할 수 있습니다.
- 정렬은 구현하지 않습니다.

### 학습지 생성: `POST /study-worksheets`

- 주어진 조건에 따라 학습지를 생성 합니다.
- 조건
    - 유형별 문제 수
    - 난이도별 문제 비율

#### Request Body

```json
{
  "name": "학습지명",
  "description": "학습지 설명",
  "condition": {
    "conceptConditions": [
      {
        "conceptId": 1,
        "count": 1
      }
    ],
    "levelConditions": [
      {
        "level": 1,
        "ratio": 0.2
      },
      {
        "level": 2,
        "ratio": 0.5
      },
      {
        "level": 3,
        "ratio": 0.3
      }
    ]
  }
}
```

| 파라미터                                | 타입   | 필수 여부 | 설명               | 조건                        |
| --------------------------------------- | ------ | --------- | ------------------ | --------------------------- |
| name                                    | string | true      | 이름               |                             |
| description                             | string | true      | 설명               |                             |
| condition                               | object | true      | 조건               |                             |
| condition.conceptConditions             | array  | true      | 유형 조건 목록     |                             |
| condition.conceptConditions[].conceptId | long   | true      | 유형 ID            |                             |
| condition.conceptConditions[].count     | int    | true      | 유형별 문제 수     |                             |
| condition.levelConditions               | array  | true      | 난이도 조건 목록   |                             |
| condition.levelConditions[].level       | int    | true      | 난이도             | 1 ~ 3 이어야 합니다.        |
| condition.levelConditions[].ratio       | float  | true      | 난이도별 문제 비율 | 비율의 합은 1이어야 합니다. |

#### Response Body

- 200 OK

  ```json
  {
    "id": 1,
    "name": "학습지명",
    "description": "학습지 설명",
    "problems": [
      {
        "id": 1,
        "problemText": "문제",
        "problemImageUri": "문제 이미지 URI",
        "answer": "정답",
        "level": 1,
        "concept": {
          "id": 1,
          "name": "유형명",
          "createdAt": "2025-11-26T18:10:43.123Z",
          "updatedAt": "2025-11-26T18:10:43.123Z"
        },
        "createdAt": "2025-11-26T18:10:43.123Z",
        "updatedAt": "2025-11-26T18:10:43.123Z"
      }
    ],
    "condition": {
      "conceptConditions": [
        {
          "conceptId": 1,
          "count": 1
        }
      ],
      "levelConditions": [
        {
          "level": 1,
          "ratio": 0.2
        },
        {
          "level": 2,
          "ratio": 0.5
        },
        {
          "level": 3,
          "ratio": 0.3
        }
      ]
    },
    "createdAt": "2025-11-26T18:10:43.123Z",
    "updatedAt": "2025-11-26T18:10:43.123Z"
  }
  ```

  | 파라미터                                | 타입   | 설명               |
    | --------------------------------------- | ------ | ------------------ |
  | id                                      | long   | 학습지 ID          |
  | name                                    | string | 이름               |
  | description                             | string | 설명               |
  | problems                                | array  | 문제 목록          |
  | problems[].id                           | long   | 문제 ID            |
  | problems[].problemText                  | string | 문제               |
  | problems[].problemImageUri              | string | 문제 이미지 URI    |
  | problems[].answer                       | string | 정답               |
  | problems[].level                        | int    | 난이도             |
  | problems[].concept                      | object | 유형               |
  | problems[].concept.id                   | long   | 유형 ID            |
  | problems[].concept.name                 | string | 유형명             |
  | problems[].concept.createdAt            | string | 생성일             |
  | problems[].concept.updatedAt            | string | 수정일             |
  | problems[].createdAt                    | string | 생성일             |
  | problems[].updatedAt                    | string | 수정일             |
  | condition                               | object | 조건               |
  | condition.conceptConditions             | array  | 유형 조건 목록     |
  | condition.conceptConditions[].conceptId | long   | 유형 ID            |
  | condition.conceptConditions[].count     | int    | 유형별 문제 수     |
  | condition.levelConditions               | array  | 난이도 조건 목록   |
  | condition.levelConditions[].level       | int    | 난이도             |
  | condition.levelConditions[].ratio       | float  | 난이도별 문제 비율 |
  | createdAt                               | string | 생성일             |
  | updatedAt                               | string | 수정일             |

- 400 Bad Request

  ```json
  {
    "code": "BAD_REQUEST",
    "errorCode": "INVALID_CONDITION_NO_CONCEPT",
    "message": "유형 조건이 없습니다."
  }
  ```

- 400 Bad Request

  ```json
  {
    "code": "BAD_REQUEST",
    "errorCode": "INVALID_CONDITION_INVALID_RATIO",
    "message": "난이도 비율이 유효하지 않습니다."
  }
  ```

#### 유의 사항

- 문제를 선별하기 위한 로직은 요구사항을 만족할 경우 임의대로 구현할 수 있습니다.
- 구현한 방법은 `과제_제출.md` 파일에 기술해 주세요.

### 학습지 목록 조회: `GET /study-worksheets`

- 학습지 목록을 조회 합니다.

#### Request Parameters

- 없음

#### Response Body

- 200 OK

  ```json
  {
    "studyWorksheets": [
      {
        "id": 1,
        "name": "학습지명",
        "description": "학습지 설명",
        "problems": [
          {
            "id": 1,
            "problemText": "문제",
            "problemImageUri": "문제 이미지 URI",
            "answer": "정답",
            "level": 1,
            "concept": {
              "id": 1,
              "name": "유형명",
              "createdAt": "2025-11-26T18:10:43.123Z",
              "updatedAt": "2025-11-26T18:10:43.123Z"
            },
            "createdAt": "2025-11-26T18:10:43.123Z",
            "updatedAt": "2025-11-26T18:10:43.123Z"
          }
        ],
        "createdAt": "2025-11-26T18:10:43.123Z",
        "updatedAt": "2025-11-26T18:10:43.123Z"
      }
    ]
  }
  ```

  | 파라미터                                       | 타입   | 설명            |
    | ---------------------------------------------- | ------ | --------------- |
  | studyWorksheets                                | array  | 학습지 목록     |
  | studyWorksheets[].id                           | long   | 학습지 ID       |
  | studyWorksheets[].name                         | string | 이름            |
  | studyWorksheets[].description                  | string | 설명            |
  | studyWorksheets[].problems                     | array  | 문제 목록       |
  | studyWorksheets[].problems[].id                | long   | 문제 ID         |
  | studyWorksheets[].problems[].problemText       | string | 문제            |
  | studyWorksheets[].problems[].problemImageUri   | string | 문제 이미지 URI |
  | studyWorksheets[].problems[].answer            | string | 정답            |
  | studyWorksheets[].problems[].level             | int    | 난이도          |
  | studyWorksheets[].problems[].concept           | object | 유형            |
  | studyWorksheets[].problems[].concept.id        | long   | 유형 ID         |
  | studyWorksheets[].problems[].concept.name      | string | 유형명          |
  | studyWorksheets[].problems[].concept.createdAt | string | 생성일          |
  | studyWorksheets[].problems[].concept.updatedAt | string | 수정일          |
  | studyWorksheets[].problems[].createdAt         | string | 생성일          |
  | studyWorksheets[].problems[].updatedAt         | string | 수정일          |
  | studyWorksheets[].createdAt                    | string | 생성일          |
  | studyWorksheets[].updatedAt                    | string | 수정일          |

#### 유의 사항

- 페이징 없이 전체 목록을 조회 합니다.
