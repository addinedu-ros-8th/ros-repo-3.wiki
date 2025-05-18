<html><head></head><body>

## 1. TCP Binary 통신

### 인터페이스 목록

| 인터페이스 ID | 이름               | 방향                   | 설명                         |
|----------------|--------------------|------------------------|------------------------------|
| AU             | 로그인 인증 요청     | Staff GUI → Main Service | 사용자 로그인 요청              |
| IS             | 상품 정보 조회 요청   | Staff GUI → Main Service | QR코드 기반 상품 조회           |
| IR             | 상품 요청           | Staff GUI → Main Service | 장바구니 기반 재고 요청         |
| CD             | 작업 취소 요청       | Staff GUI → Main Service | 진행 중 작업 중단              |
| TR             | 작업 상태 확인 요청   | Staff GUI → Main Service | 특정 작업의 완료 여부 확인      |
| TR_NOTIFY        | 작업 상태 변경 알림 | Main Service -> Staff GUI | 작업 상태가 변경될 때 푸시되는 알림 메시지
| IN             | AI 인식 결과 수신    | AI Server → Main Service | 객체 인식 결과 보고            |

---

### [AU] 로그인 인증 요청

**방향:** Staff GUI → Main Service  
**설명:** 사용자 로그인을 위해 인증 요청을 전송

**Request**

| Offset | Length | Name       | Type     | Description       |
|--------|--------|------------|----------|-------------------|
| 0      | 2      | cmd        | char[2]  | "AU"              |
| 2      | 32     | user_name  | char[32] | 사용자 이름       |
| 34     | 32     | password   | char[32] | 비밀번호          |

**Response**

| Offset | Length | Name       | Type     | Description                 |
|--------|--------|------------|----------|-----------------------------|
| 0      | 2      | cmd        | char[2]  | "AU"                        |
| 2      | 1      | status     | uint8    | 0x00 성공 / 0x01 실패       |
| 3      | 4      | user_id    | uint32   | 사용자 ID (성공 시)         |
| 7      | 1      | user_role  | uint8    | 사용자 역할(STAFF/MANAGER)  |

---

### [IS] 상품 정보 조회 요청

**방향:** Staff GUI → Main Service  
**설명:** QR코드를 기반으로 상품 정보를 조회

**Request**

| Offset | Length | Name         | Type     | Description        |
|--------|--------|--------------|----------|--------------------|
| 0      | 2      | cmd          | char[2]  | "IS"               |
| 2      | 16     | qr_code_value| char[16] | QR코드 데이터       |

**Response**

| Offset | Length | Name       | Type     | Description        |
|--------|--------|------------|----------|--------------------|
| 0      | 2      | cmd        | char[2]  | "IS"               |
| 2      | 1      | status     | uint8    | 0x00 성공 / 0x01 실패 |
| 3      | 32     | name       | char[32] | 상품 이름          |
| 35     | 4      | size       | uint32   | 사이즈             |
| 39     | 16     | color      | char[16] | 색상 이름          |
| 55     | 4      | quantity   | uint32   | 재고 수량          |
| 59     | 16     | location   | char[16] | 위치 코드          |

---

### [IR] 장바구니 기반 상품 요청

**방향:** Staff GUI → Main Service  
**설명:** 장바구니의 상품들로 Delivery 및 Task들을 생성하고 목적지를 설정

**Request**

| Offset | Length     | Name         | Type      | Description                   |
|--------|------------|--------------|-----------|-------------------------------|
| 0      | 2          | cmd          | char[2]   | "IR"                          |
| 2      | 4          | user_id      | uint32    | 사용자 ID                     |
| 6      | 2          | item_count   | uint16    | 장바구니 항목 수 N            |
| 8      | 2          | destination  | char[2]   | 배송 목적지 ("G1"~"G8")       |
| 10     | N × 12     | items[N]     | struct[]  | 장바구니 항목 목록            |

**Item 구조 (items[])**

| Offset | Length | Name           | Type    | Description            |
|--------|--------|----------------|---------|------------------------|
| 0      | 4      | shoes_model_id | uint32  | 신발 모델 ID           |
| 4      | 4      | location_id    | uint32  | 출발 위치 (랙 ID)      |
| 8      | 4      | quantity       | uint32  | 요청 수량 (=Task 수)   |

**Response**

| Offset | Length | Name         | Type     | Description                   |
|--------|--------|--------------|----------|-------------------------------|
| 0      | 2      | cmd          | char[2]  | "IR"                          |
| 2      | 1      | status       | uint8    | 0x00 성공 / 0x01 실패         |
| 3      | 4      | delivery_id  | uint32   | 생성된 Delivery ID            |
| 7      | 4      | first_task_id| uint32   | 첫 번째 Task ID               |

---

### [CD] 배송 취소 요청

**방향:** Staff GUI → Main Service  
**설명:** 첫 Task가 TO_DO 또는 IN_PROGRESS 상태일 경우만 취소 가능

**Request**

| Offset | Length | Name         | Type     | Description             |
|--------|--------|--------------|----------|-------------------------|
| 0      | 2      | cmd          | char[2]  | "CD"                    |
| 2      | 4      | user_id      | uint32   | 사용자 ID               |
| 6      | 4      | delivery_id  | uint32   | 취소할 Delivery ID       |

**Response**

| Offset | Length | Name         | Type     | Description             |
|--------|--------|--------------|----------|-------------------------|
| 0      | 2      | cmd          | char[2]  | "CD"                    |
| 2      | 1      | status       | uint8    | 0x00 성공 / 0x01 실패   |
| 3      | 4      | delivery_id  | uint32   | 요청된 Delivery ID      |

---

### [TR] 작업 상태 확인 요청

**방향:** Staff GUI → Main Service  
**설명:** 로그인 후 남은 작업 상태 확인 (진행 중/완료 Task)

**Request**

| Offset | Length | Name     | Type     | Description      |
|--------|--------|----------|----------|------------------|
| 0      | 2      | cmd      | char[2]  | "TR"             |
| 2      | 4      | user_id  | uint32   | 사용자 ID        |

**Response**

| Offset | Length     | Name              | Type        | Description                   |
|--------|------------|-------------------|-------------|-------------------------------|
| 0      | 2          | cmd               | char[2]     | "TR"                          |
| 2      | 1          | status            | uint8       | 0x00 성공 / 0x01 실패         |
| 3      | 2          | done_count        | uint16      | 완료된 Task 수                |
| 5      | 1          | in_progress_count | uint8       | 진행 중 Task 수               |
| 6      | N × 32     | in_progress_names | char[32][]  | 진행 중인 신발 모델명 목록    |

```json
예시 응답:
{
  "cmd": "TR",
  "status": 0,
  "done_count": 2,
  "in_progress_count": 1,
  "in_progress_names": ["Nike Air Zoom"]
}
```

---

## [TR_NOTIFY] 작업 상태 변경 알림

**방향:** Main Service → Staff GUI
**설명:** 작업 상태가 변경될 때 Staff GUI에 비동기적으로 푸시되는 알림 메시지.
**형태:** PUSH (비동기)

---

### 구조

**Push Message**

| Offset | Length | Name               | Type      | Description              |
| ------ | ------ | ------------------ | --------- | ------------------------ |
| 0      | 2      | cmd                | char\[2]  | "TR"                     |
| 2      | 4      | delivery\_id       | uint32    | 작업이 속한 Delivery ID       |
| 6      | 4      | task\_id           | uint32    | 변경된 Task ID              |
| 10     | 1      | task\_status       | uint8     | Task 상태 (enum)           |
| 11     | 32     | shoes\_model\_name | char\[32] | 신발 모델명 (UTF-8 문자열)       |
| 43     | 8      | timestamp          | uint64    | 상태 변경 시각 (UNIX Epoch ms) |

---

### 상태 코드 (`task_status`)

| 값    | 의미           |
| ---- | ------------ |
| 0x00 | TO\_DO       |
| 0x01 | IN\_PROGRESS |
| 0x02 | DONE         |
| 0x03 | CANCELLED    |
| 0xFF | UNKNOWN      |

---

### 예시

| 필드                 | 값                   |
| ------------------ | ------------------- |
| cmd                | "TR"                |
| delivery\_id       | 1001                |
| task\_id           | 2005                |
| task\_status       | 0x01 (IN\_PROGRESS) |
| shoes\_model\_name | "Nike Air Zoom"     |
| timestamp          | 1716003600000       |

---

### [IN] AI 인식 결과 수신

**방향:** AI Server → Main Service  
**설명:** 객체 인식 결과 보고. Main Service는 수신 즉시 처리

**Push Message**

| Offset | Length | Name        | Type     | Description                |
|--------|--------|-------------|----------|----------------------------|
| 0      | 2      | cmd         | char[2]  | "IN"                       |
| 2      | 1      | roscar_id   | uint8    | 로봇 ID                    |
| 3      | 1      | result_code | uint8    | 0x00=Person, 0x01=Roscar   |

**Response**

| Offset | Length | Name    | Type    | Description              |
|--------|--------|---------|---------|--------------------------|
| 0      | 2      | cmd     | char[2] | "IN"                     |
| 2      | 1      | status  | uint8   | 0x00 성공 / 0x01 실패     |

**result_code 매핑**

| 코드   | 객체 유형       |
|--------|------------------|
| 0x00   | Person           |
| 0x01   | Roscar           |
| 0xFF   | 기타/알 수 없음  |

---

## 2. UDP 통신

### 인터페이스 목록

| 인터페이스 ID | 이름             | 방향                       | 설명                         |
|----------------|------------------|----------------------------|------------------------------|
| VF             | 영상 프레임 전송   | Video Sender → AI Server   | Pi Camera 영상 전송           |

---

### [VF] 영상 프레임 전송

**방향:** Video Sender → AI Server  
**설명:** 로봇이 수집한 영상 데이터를 실시간 전송

**Packet**

| Offset | Length      | Name        | Type      | Description          |
|--------|-------------|-------------|-----------|----------------------|
| 0      | 1           | roscar_id   | uint8     | 송신 로봇 ID         |
| 1      | 4           | frame_size  | uint32    | 이미지 바이트 길이   |
| 5      | frame_size  | image_bytes | bytes[]   | 이미지 바이너리 데이터 |


## 3. ROS2 Topic (.msg)

## 4. ROS2 Service (.srv)

## 5. ROS2 Action (.action)

</body></html>