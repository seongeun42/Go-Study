## 1단계 — 언어 기본기

**Ch.0 — 프로젝트 세팅**
`go mod init`, `go run` vs `go build`, VSCode 환경

**Ch.1 — 변수, 상수, 기본 타입**
`var`, `:=`, `const`, `iota`, 제로값, 타입 변환(암묵적 변환 없음)

**Ch.2 — 제어 흐름**
`if`(초기화문 포함), `for`의 네 가지 얼굴, `switch`, `fallthrough`, `defer` 맛보기

**Ch.3 — 함수**
다중 반환값, 이름 있는 반환값, 가변 인자, 일급 함수, 클로저

**Ch.4 — 에러 처리**
`error` 타입, `if err != nil`, `errors.New` / `fmt.Errorf`, `%w` 래핑, `errors.Is` / `errors.As`

**Ch.5 — 배열과 슬라이스**
배열 vs 슬라이스, 내부 구조(포인터/길이/용량), `append` 재할당, 메모리 공유 함정

**Ch.6 — 맵**
`make` vs 리터럴, comma ok 관용구, 순회 순서 랜덤, 제로값 함정

**Ch.7 — 포인터와 값 전달**
모두 값 복사, `&`와 `*`, 포인터 사용 기준, `new`

**Ch.8 — 구조체**
정의와 초기화, 임베딩, 익명 구조체, 구조체 비교

**Ch.9 — 메서드와 리시버**
값 리시버 vs 포인터 리시버, 메서드 셋

**Ch.10 — 1단계 종합 프로젝트**
배운 것만으로 만드는 작은 CLI 프로그램

## 2단계 — 인터페이스와 동시성

**Ch.11 — 인터페이스 기초**
암묵적 구현(implements 선언 없음), 인터페이스 값의 내부(타입 + 값), `nil` 인터페이스 함정, 빈 인터페이스와 `any`

**Ch.12 — 인터페이스 실전**
타입 단언(`.(T)`)과 타입 스위치, 작은 인터페이스 철학(`io.Reader` / `io.Writer` / `fmt.Stringer`), 표준 라이브러리 인터페이스 구현해보기

**Ch.13 — 제네릭**
타입 파라미터 `[T any]`, 제약(constraints), 언제 제네릭이고 언제 인터페이스인가

**Ch.14 — goroutine**
`go` 키워드, 동작 모델(OS 스레드와의 관계), main 종료 시 전부 죽는 문제, goroutine 누수 개념

**Ch.15 — 채널 기초**
`chan`, `make(chan T)`, 송수신 블로킹 동작, unbuffered vs buffered, `close`와 수신 측 comma ok

**Ch.16 — 채널 패턴**
채널 방향(`<-chan`, `chan<-`), `range`로 채널 순회, 파이프라인 패턴, fan-in / fan-out

**Ch.17 — select**
다중 채널 대기, `default`로 논블로킹, 타임아웃 패턴, done 채널로 취소 신호

**Ch.18 — sync 패키지**
`Mutex` / `RWMutex`, `WaitGroup`, `Once`, 채널 vs 뮤텍스 선택 기준, `-race` 플래그로 데이터 레이스 탐지

**Ch.19 — panic과 recover**
panic의 전파, `defer` + `recover` 패턴, 에러 vs panic 구분 기준(라이브러리는 panic하지 않는다)

**Ch.20 — 2단계 종합 프로젝트**
goroutine + 채널 + select를 쓰는 동시성 프로그램 (예: 여러 작업을 병렬 처리하고 결과를 모으는 워커 풀)

## 3단계 — 실전 감각

**Ch.21 — 패키지와 프로젝트 구조**
패키지 나누기, 가시성 규칙(대문자 = export), `internal` 디렉토리, 순환 참조 금지, 표준 레이아웃 관례

**Ch.22 — 구조체 태그와 JSON**
`encoding/json`, `json:"name"` 태그, `omitempty`, 마샬/언마샬, 태그와 export 규칙의 관계

**Ch.23 — context**
`context.Context`의 목적, 취소 전파, `WithCancel` / `WithTimeout` / `WithDeadline`, context를 첫 인자로 넘기는 관례

**Ch.24 — 테스트**
`go test`, `_test.go` 규칙, 테이블 주도 테스트, 서브테스트(`t.Run`), 벤치마크 맛보기

**Ch.25 — 표준 라이브러리 투어**
`time`, `strings` / `strconv`, `os` / `io` / `bufio`, `net/http` 기초(클라이언트와 초간단 서버)

**Ch.26 — 외부 의존성**
`go get`, `go.sum`의 역할, 시맨틱 버저닝, 의존성 하나 붙여보기

**Ch.27 — 최종 종합 프로젝트**
전 단계 총동원: 동시성 + JSON + context + 테스트가 들어간 작은 실용 프로그램 (예: 여러 URL을 동시에 요청해서 결과를 JSON으로 정리하는 CLI, 또는 간단한 HTTP API 서버)