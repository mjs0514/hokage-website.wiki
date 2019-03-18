## Naming Convention

1. Table
   * 모두 대문자 사용
   * 단어 구분은 underscore(_)
   * prefix는 만드는 사람이 통일되게 만들기로
   * ex) USER_INFO

2. Column
   * 모두 소문자 사용
   * 단어 구분은 underscore(_)
   * fk 같은 경우는 referenceTableName_columnName 으로 참조하고 있는 테이블의 이름을 소문자로 명시
   * 단어 구분을 underscore(_)로 하는대신 FK임을 확인했다면 머리말(prefix)는 참조 테이블의 PK인 것을 주의
   * ex) USER_INFO 테이블에서 사용자의 이름 컬럼은 name DEPARTMENT 테이블의 부서 이름을 외래키로 가질 경우 department_name으로 명시

3. ETC
   * table, column의 주석을 항상 작성하기
   * 테이블 스키마 생성 및 삭제와 주석 관련 쿼리문을 .sql 파일로 관리하기
