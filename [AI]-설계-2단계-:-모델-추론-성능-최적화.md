# 성능 지표

## LLM 성능 지표

| 지표                           | 설명                       | 단위         |
| ---------------------------- | ------------------------ | ---------- |
| TTFT (Time To First Token)   | 요청 후 첫 번째 토큰이 생성되기까지의 시간 | ms         |
| TPOT (Time Per Output Token) | 토큰 하나를 생성하는 데 걸리는 평균 시간  | ms         |
| Throughput                   | 초당 생성되는 토큰 수             | tokens/sec |
| Latency                      | 요청부터 전체 응답 완료까지의 시간      | ms         |
| 동시 요청 처리량                    | 동시에 처리 가능한 요청 수          | requests   |

### 비교 변수

| 변수          | 비교 항목                                               |
| ----------- | --------------------------------------------------- |
| 모델 크기       | 7B, 14B 등 파라미터 수에 따른 성능 차이                          |
| 양자화 방식      | FP16, INT8, INT4 등에 따른 성능/정확도 trade-off |
| KV Cache 설정 | 캐시 크기, 압축 방식에 따른 메모리/속도 영향                          |
| 최대 출력 길이    | max_tokens 설정에 따른 성능 변화                             |

---

## STT 성능 지표

### Whisper 성능 지표

| 지표                     | 설명                 | 단위    |
| ---------------------- | ------------------ | ----- |
| RTF (Real-Time Factor) | 오디오 길이 대비 처리 시간 비율 | ratio |
| WER (Word Error Rate)  | 음성 인식 정확도          | %     |
| 추론 시간                  | 오디오 파일 처리 완료까지의 시간 | ms    |

### 비교 변수

|변수|비교 항목|
|---|---|
|Batch Size|동시 처리 오디오 수에 따른 처리량 변화|
|Beam Size|탐색 너비에 따른 정확도/속도 trade-off|
|모델 크기|tiny, base, small, medium, large 등 크기별 성능 차이|

---

## 공통 지표

|지표|설명|단위|
|---|---|---|
|Cold Start 시간|Serverless 환경에서 컨테이너 시작까지의 시간|sec|
|API별 E2E 응답 시간|클라이언트 요청부터 응답 수신까지의 전체 시간|ms|

### API별 측정 대상

|API|측정 포인트|
|---|---|
|`/api/v1/resume/generate`|비동기 작업 등록 시간 + 콜백까지 총 소요 시간|
|`/api/v2/resume/edit`|비동기 작업 등록 시간 + 콜백까지 총 소요 시간|
|`/api/v2/interview`|LLM 질문 생성 + 검증 시간|
|`/api/v2/interview/chat`|LLM 채팅 응답 생성 시간|
|`/api/v2/stt/transcribe`|STT 처리 시간|
|`/api/v2/interview/end`|개별 피드백 병렬 생성 + 종합 피드백 생성 시간|
