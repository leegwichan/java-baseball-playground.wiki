- 기능 요구 사항 수정
  - 입력 받은 값에 중복된 숫자가 있으면 중복되면 에러를 발생하도록 함
    - 기능 요구 사항에 따로 명시되어 있지 않았으나 프로그램 도메인 이해를 통해 추가 해야겠다고 느낌

- 코드 개선 사항
  - class Naming을 실제 제품에서 사용하는 용어로 바꾸기
    - ex) RandomNotOverlappedNumberGenerator -> BaseballNumberGenerator
  - Sonarlint에서 제안하는 문제 고치기
  - Enum == 기호 개선
    - enum에 method를 구현하여 호출을 통해 판단할 것