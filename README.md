# Java 문제 풀이 · 주차별 연습

주차별로 Java 문제를 풀면서 **기초 → 중급 → 심화**를 단계적으로 연습하고 정리하는 저장소입니다.  
코딩테스트 기본기와 Java 문법/자료구조 감각을 꾸준히 유지하는 게 목표예요.

---

## 바로가기
- **Week01**
  - [basic](./week01/basic)
  - [intermediate](./week01/intermediate)
  - [advanced](./week01/advanced)
- **Week02**
  - [basic](./week02/basic)
  - [intermediate](./week02/intermediate)
  - [advanced](./week02/advanced)
- **Week03**
  - [basic](./week03/basic)

---

## 진행 현황
- Week01: basic / intermediate / advanced ✅
- Week02: basic / intermediate / advanced ✅
- Week03: basic ✅

---

## 폴더 구조
```bash
week01/
  basic/         # 기초 문제
  intermediate/  # 중급 문제
  advanced/      # 심화 문제
week02/
  basic/
  intermediate/
  advanced/
week03/
  basic/
```

---

## 커밋 규칙
- **문제 1개 = 커밋 1개**를 권장합니다.  
- 커밋 메시지 예시
  - feat(week02/basic): add ReverseString.java  
  - fix(week01/intermediate): correct logic for TwoSum.java

---

## 실행 방법
저장소 루트에서 아래 예제를 컴파일해 봅니다. 소스 첫 줄의 `package week01.advanced;`를 실행할 클래스 이름 앞에 붙여야 합니다.

```sh
javac -encoding UTF-8 -d out week01/advanced/SnailArray.java
java -cp out week01.advanced.SnailArray
```

숫자 `4`를 입력하면 1부터 16까지 시계 방향으로 채운 4×4 배열이 출력됩니다. [이미 채운 칸을 확인하는 풀이](week01/advanced/SnailArray.java)와 [경계 축소 풀이](week01/advanced/SnailArray2.java)를 비교할 수 있습니다.

## 관련 기록

- [2차원 배열 예제 복습](https://hyebin-dev.github.io/posts/week01-review/)
- [주차별 Java 연습 방법](https://hyebin-dev.github.io/posts/java-practice-routine/)
- [플랫폼별 Java 코딩테스트 풀이](https://github.com/hyebin-dev/java-coding-test)

## 복습 범위 및 저장소 구분

- 주차별 알고리즘 풀이와 여러 접근법 비교: 이 저장소의 `week01`~`week03`.
- Java 문법, 객체지향, 스트림, 파일 입출력 등 수업 실습: [java_25-09-22](https://github.com/hyebin-dev/java_25-09-22).
- 채점 플랫폼에서 통과한 문제와 복습 관리: [java-coding-test](https://github.com/hyebin-dev/java-coding-test).

동일 주제를 학습하더라도 수업 원본과 독립 연습은 역할이 다르므로 임의로 합치거나 삭제하지 않습니다. 복습할 때는 입력 조건·경계값·시간 복잡도를 먼저 설명한 뒤 다른 풀이와 비교합니다.
