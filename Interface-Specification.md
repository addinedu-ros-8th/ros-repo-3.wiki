<html><head></head><body>

## 1. TCP Binary 통신

인터페이스 ID | 이름 | 방향 (송신 → 수신) | 설명
-- | -- | -- | --
AU | 로그인 인증 요청 | Staff GUI → Main Service | 사용자 로그인 요청
IS | 상품 정보 조회 요청 | Staff GUI → Main Service | QR코드 기반 상품 조회
IR | 상품 요청 | Staff GUI → Main Service | 장바구니 기반 재고 요청
CK | 작업 취소 요청 | Staff GUI → Main Service | 진행 중 작업 중단
TR | 작업 상태 확인 요청 | Staff GUI → Main Service | 특정 작업의 완료 여부 확인
IN | AI 인식 결과 수신 | AI Server → Main Service | 객체 인식 결과 보고


<h3>[AU] 로그인 인증 요청</h3>
<p><strong>방향:</strong> Staff GUI → Main Server</p>
<p><strong>설명:</strong> 사용자 로그인을 위해 인증 요청을 전송합니다.</p>
<p><strong>Request</strong></p>

Offset | Length | Name | Type | Description
-- | -- | -- | -- | --
0 | 2 | cmd | char[2] | "AU"
2 | 32 | user_name | char[32] | 사용자 이름
34 | 32 | password | char[32] | 비밀번호


<h3>[IS] 상품 정보 조회 요청</h3>
<p><strong>방향:</strong> Staff GUI → Main Server</p>
<p><strong>설명:</strong> QR코드를 기반으로 상품 정보를 조회합니다.</p>
<p><strong>Request</strong></p>

Offset | Length | Name | Type | Description
-- | -- | -- | -- | --
0 | 2 | cmd | char[2] | "IS"
2 | 16 | qr_code_value | char[16] | QR코드 데이터


<hr>
<p><strong>예시 요청 (Binary 관점 구조)</strong></p>
<pre><code>Cmd:     'IR' (2 bytes)
user_id: 0x00000007
count:   0x0002
destination:    'G4'
items: [
  [101, 1, 2],
  [103, 2, 1]
]
</code></pre>
<blockquote>
<p>Note:</p>
<ul>
<li>전체 Task는 반환되지 않음. 필요 시 별도 /task/query_status 등을 통해 조회.</li>
<li>실패 시 delivery_id, task_id는 미포함 또는 0 처리.</li>
</ul>
</blockquote>

<hr>
<h3>[CD] 배송 취소 요청 (CancelDeliveryRequest)</h3>
<p><strong>방향:</strong> Staff GUI → Main Service</p>
<p><strong>설명:</strong> 특정 Delivery를 취소하려는 요청.</p>
<p>Delivery에 연결된 첫 번째 Task가 TO_DO 또는 IN_PROGRESS일 경우에만 취소 가능.</p>
<p>하나라도 DONE 상태 Task가 존재하면 취소는 거부됨.</p>
<hr>
<p><strong>Request</strong></p>

Offset | Length | Name | Type | Description
-- | -- | -- | -- | --
0 | 2 | Cmd | char[2] | "CD"
2 | 4 | user_id | uint32 | 요청자 사용자 ID
6 | 4 | delivery_id | uint32 | 취소 대상 Delivery ID


<blockquote>
<p>단, in_progress_names는 최대 N개를 제한하거나, 가변 길이 JSON 응답 등으로 처리할 수도 있음</p>
<p>(단순화를 위해 여기는 고정된 문자열 배열로 표현)</p>
</blockquote>
<hr>
<p><strong>예시 응답</strong></p>
<pre><code>{
  &quot;cmd&quot;: &quot;TR&quot;,
  &quot;status&quot;: 0x00,
  &quot;done_count&quot;: 2,
  &quot;in_progress_count&quot;: 1,
  &quot;in_progress_names&quot;: [&quot;Nike Air Zoom&quot;]
}
</code></pre>
<hr>

<h3>[IN] AI 인식 결과 수신 (AIResultNotification)</h3>
<p><strong>방향:</strong> AI Server → Main Service</p>
<p><strong>설명:</strong> AI Server의 Object Detector가 감지한 객체 결과를 Main Service에 수동 요청 없이 직접 전달하는 메시지입니다.</p>
<p>Main Service는 수신 즉시 결과를 분석하고, 필요 시 Mobile Controller에 ROS2 명령을 발송합니다.</p>
<hr>
<p><strong>Push Message</strong></p>

Offset | Length | Name | Type | Description
-- | -- | -- | -- | --
0 | 2 | Cmd | char[2] | "IN"
2 | 1 | roscar_id | uint8 | 감지를 수행한 로봇 ID
3 | 1 | result_code | uint8 | 인식 결과 코드 (0x00=Roscar, 0x01=Person)

<hr>
<p><strong>Response</strong></p>

Offset | Length | Name | Type | Description
-- | -- | -- | -- | --
0 | 2 | Cmd | char[2] | "IN"
2 | 1 | status | uint8 | 0x00 처리 성공 / 0x01 실패

<hr>
<p><strong>예시 메시지</strong></p>
<pre><code>Cmd:        &quot;IN&quot;
roscar_id:  2
result_code: 0x00  (사람 감지)

</code></pre>
<hr>
<p><strong>참고: result_code 매핑 예시</strong></p>

코드 | 객체 유형
-- | --
0x00 | Person
0x01 | Roscar
0xFF | 기타/알 수 없음

<hr>

## 2. UDP 통신

인터페이스 ID | 이름 | 방향 (송신 → 수신) | 설명
-- | -- | -- | --
VF | 영상 프레임 전송 | Video Sender → AI Server | Pi Camera 영상 전송 (MediaFrame)

<h3>[VF] 영상 프레임 전송</h3>
<p><strong>방향:</strong> Video Sender → AI Server</p>
<p><strong>설명:</strong> 로봇이 수집한 영상 데이터를 실시간으로 AI 서버에 전송합니다.</p>
<p><strong>Packet</strong></p>

Offset | Length | Name | Type | Description
-- | -- | -- | -- | --
0 | 1 | roscar_id | uint8 | 송신 로봇 ID
1 | 4 | frame_size | uint32 | 이미지 바이트 길이
5 | frame_size | image_bytes | bytes[] | 이미지 바이너리 데이터

## 3. ROS2 Topic (.msg)

## 4. ROS2 Service (.srv)

## 5. ROS2 Action (.action)

</body></html>