Welcome to the QuizGame wiki!

# QuizGame 프로젝트

## 프로젝트 개요
- 이 프로젝트는 클라이언트-서버 기반의 퀴즈 게임 애플리케이션입니다.
- **서버**는 퀴즈 질문 세트를 관리하며, 클라이언트의 요청을 처리합니다.
- **클라이언트**는 서버와 연결하여 퀴즈 질문에 실시간으로 답변을 제출합니다.
- 클라이언트와 서버 간 통신은 **ASCII 기반 메시지 프로토콜**을 사용하여 이루어집니다.

---

## 설계 구조 (Architecture)
### 다이어그램
아래 다이어그램은 클라이언트와 서버 간의 데이터 흐름과 상호작용을 나타냅니다.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: Connection Request
    Server-->>Client: Quiz Question
    Client->>Server: Answer Submission
    Server-->>Client: Feedback
    Server-->>Client: Final Score

---

## 주요 동작

### 서버
- 클라이언트 요청 수락.
- 질문 전송 및 정답 평가.
- 피드백 및 최종 점수 전송.

### 클라이언트
- 서버 연결 및 질문 요청.
- 답변 제출 및 피드백 수신.

---

## 프로토콜 정의

### 메시지 형식
1. **질문 전송 (Server → Client):**
   - **형식**: `Question: [질문 내용]`
   - **예시**: `Question: What is the capital of France?`

2. **답변 전송 (Client → Server):**
   - **형식**: `Your answer: [답변 내용]`
   - **예시**: `Your answer: Paris`

3. **피드백 전송 (Server → Client):**
   - **형식**:
     - 정답: `Correct!`
     - 오답: `Incorrect! The correct answer is: [정답 내용]`
   - **예시**: `Incorrect! The correct answer is: 12`

4. **최종 점수 전송 (Server → Client):**
   - **형식**: `Quiz finished! Your final score is: [점수]`
   - **예시**: `Quiz finished! Your final score is: 3`

---

## 데이터 흐름
1. **클라이언트 → 서버**: 연결 요청 (`Connection Request`)
2. **서버 → 클라이언트**: 질문 전송 (`Quiz Question`)
3. **클라이언트 → 서버**: 답변 제출 (`Answer Submission`)
4. **서버 → 클라이언트**: 피드백 전송 (`Feedback`)
5. **서버 → 클라이언트**: 최종 점수 전송 (`Final Score`)

---

## 코드 주요 부분 설명

### 서버 코드
#### Main Method:
- 서버 소켓을 생성하고 클라이언트의 연결 요청을 수락합니다.
- 각 클라이언트는 별도의 스레드(Thread)를 통해 처리됩니다.

#### ClientHandler Class:
- 각 클라이언트의 요청을 처리하며, 질문 전송, 답변 수신 및 평가, 점수 계산을 수행합니다.

### 클라이언트 코드
#### Main Method:
- 서버 연결 정보(`server_info.dat`)를 읽어 서버에 연결합니다.
- 서버에서 받은 질문에 답변하고, 결과를 출력합니다.
