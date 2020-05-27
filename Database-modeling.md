> 데이터베이스 스키마, 모델링

## 데이터베이스 도메인 정의

- user: 서비스 사용자
- study: 스터디 그룹
- study_member: 스터디 그룹 회원
- category: 스터디 그룹 카테고리
- activity_picture: 스터디 그룹 활동사진
- schedule: 스터디 그룹 일정

## 스키마 정의

Table: **user**
| Field | DataType |
| --- | --- |
| users_id | INTEGER |
| categoty_id | INTEGER |
| email | VARCHAR(50) |
| password | VARCHAR(20) |
| name | VARCHAR(20) |
| birthday | DATETIME |
| cellphone | VARCHAR(20) |
| gender | VARCHAR(1) |


Table: **study**
| Field | DataType |
| --- | --- |
| study_id | INTEGER |
| categoty_id | INTEGER |
| title | VARCHAR(50) |
| limit | INTEGER |
| description | VARCHAR(20) |
| birthday | VARCHAR(200) |
| create_at | TIMESTAMP |
| update_at | TIMESTAMP |

Table: **study_member**
| Field | DataType |
| --- | --- |
| study_member_id | INTEGER |
| study_id | INTEGER |
| users_id | INTEGER |
| is_manager | BOOLEAN |

Table: **category**
| Field | DataType |
| --- | --- |
| categoty_id | INTEGER |

Table: **activity_picture**
| Field | DataType |
| --- | --- |
| activity_picture_id | INTEGER |
| study_id | INTEGER |
| path | VARCHAR(200) |
| create_at| TIMESTAMP |
| update_at| TIMESTAMP |

Table: **schedule**
| Field | DataType |
| --- | --- |
| schedule_id | INTEGER |
| study_id | INTEGER |
| datetime | DATETIME |
| place| VARCHAR(20) |
| address| VARCHAR(200) |
| title| VARCHAR(50) |
| description| VARCHAR(200) |

## 모델링

![modeling](/wisestudy/wisestudy-document/blob/master/images/db/modeling.png)

**Contraint**
| Table | Relation | PK, FK |
| --- | --- | --- |
| category > users | N:1 | FK: category_id |
| study > study_member | N:1 | FK: study_id |
| users > study_member | N:1 | FK: users_id |
| category > study | N:1 | FK: category_id |
| study > activity_picture | N:1 | FK: study_id |
| study > schedule | N:1 | FK: study_id | 

