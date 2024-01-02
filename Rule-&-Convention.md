# Git Commit Messages Convention
- Format
 
`Type : Subject`
  - Type
      * feat: 새로운 기능 추가
      * fix: 버그 수정
      * build: 빌드 관련 파일 수정
      * ci: CI관련 설정 수정
      * docs: 문서(문서 추가, 수정, 삭제)
      * style: 스타일(코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없는 경우)
      * refactor: 코드 리팩토링
      * test: 테스트(테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없는 경우)
      * chore: 기타 변경사항(빌드 스크립트 수정 등)
  - Subject
      * 제목은 50자를 넘기지 않고, 마침표를 붙이지 않습니다.
      * 제목에 커밋 타입을 함께 작성합니다.
      * 과거 시제를 사용하지 않고 명령조로 작성합니다.
      * 제목과 본문은 한 줄 띄워 분리합니다.
      * 이슈에 관련된 내용이라면 이슈 번호를 붙힙니다.
   
  # Code Convention

  [Naver Code Convention](https://naver.github.io/hackday-conventions-java/#_intellij)
  

  # PR Rules
  - PR 메시지는 다음을 따른다.
    - 제목 : [#이슈번호] 제목
    - 내용 : 왜, 무엇이 바뀌었는지 이해하기 쉽게 적는다.
  - 1개의 커밋에는 1개의 행위만, 1개의 PR에는 1개의 작업만 담을 것을 권장한다.
  - PR은 반드시 1명 이상의 리뷰어로부터 approved 를 받아야 merge 할 수 있다.
 
  
