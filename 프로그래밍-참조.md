## 데이터베이스에서 값을 저장할 때 참조해야할 점

### 1. 날짜 데이터 가져올 때

테이블에서 날짜를 저장하는 속성으로 DATE자료형 및 DATETIME과 TIMESTAMP로 되어있는것들이 있습니다.

DATETIME은 JAVA.sql.date와 동일하며 TIMESTAMP는 JAVA.sql.date를 상속을 받기 때문에 변수를 

선언할 때 java.sql.date형으로 선언하거나 java.util.date로 선언하면 됩니다.

(java.sql.date는 java.util.date를 상속받습니다)

