> 데이터베이스 스키마, 모델링

## 데이터베이스 도메인 정의

- user: 서비스 사용자
- study: ddd
- category: ddd
- ...

## 스키마 정의

Table: **user**
| Field | DataType |
| --- | --- |
| name | VARCHAR(50) |
| ... | .... |

## 모델링

![modeling](/wisestudy/wisestudy-document/blob/master/images/db/modeling.png)

**Contraint**
| Table | Relation | PK, FK |
| --- | --- | --- |
| category > user | N:1 | FK: category_id |
| ... | .... |

