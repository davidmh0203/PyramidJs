# PyramidJs — 초기 웹·Python 프로젝트 기록

**JavaScript 피라미드 출력 실습과 초기 Python·Flask 프로젝트를 함께 보관한 저장소입니다.**

## 저장소의 성격

이 저장소는 하나의 애플리케이션만 담은 구조가 아닙니다. 초기 실습 과정에서 여러 작업 폴더가 함께 커밋되어 있어, 폴더별 목적과 별도 발전 저장소를 구분해 확인하는 것이 좋습니다.

| 폴더 | 다루는 문제와 접근 |
| --- | --- |
| `pyramid_JS/` | 반복문과 입력을 이용한 피라미드 모양 출력 |
| `Self_Project/` | 지니 재생목록과 YouTube 검색을 연결하는 초기 Python 코드 |
| `busAlert/` | 통학 안내 웹 UI의 초기 Flask 코드 |
| `음악플리/` | 플레이리스트 서비스의 요구사항·설계 과정 기록 |
| `AutoSubtitle/` | 초기 파일 골격 |

## 기술 스택

HTML · JavaScript · Python · Flask · 템플릿 · 웹 데이터 수집 코드

## 실행

정적 실습은 다음과 같이 확인합니다.

```bash
python3 -m http.server 8000
```

`http://localhost:8000/pyramid_JS/index.html` 또는 `advanceIndex.html`에 접속합니다. Python 하위 프로젝트는 각자의 외부 API·OAuth·패키지 설정을 별도로 준비해야 하며 이 저장소에 통합 실행 명세는 없습니다.

## 이후 발전 프로젝트

- [busETA — 셔틀언제와](https://github.com/davidmh0203/busETA)
- [Genie2YT — 초기 변환 실험](https://github.com/davidmh0203/Genie2YT)
- [genie2yt-enhanced — 설계와 매칭 로직 확장](https://github.com/davidmh0203/genie2yt-enhanced)

## 구현 범위

과거 코드와 문서의 기록입니다. 모든 하위 폴더가 독립 실행 가능한 완성 앱은 아닙니다. 로컬 DevMH 아래에 있는 모든 프로젝트가 이 원격 저장소에 등록되어 있다는 뜻도 아닙니다.
