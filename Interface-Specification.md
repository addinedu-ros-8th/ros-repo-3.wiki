<html><head></head><body>

## 1. TCP Binary 통신

인터페이스 ID | 이름 | 방향 (송신 → 수신) | 설명
-- | -- | -- | --
AU | 로그인 인증 요청 | Staff GUI → Main Service | 사용자 로그인 요청
IS | 상품 정보 조회 | Staff GUI → Main Service | QR코드 기반 상품 조회
IR | 상품 요청 | Staff GUI → Main Service | 장바구니 기반 재고 요청
CK | 작업 취소 요청 | Staff GUI → Main Service | 진행 중 작업 중단
TR | 작업 상태 확인 요청 | Staff GUI → Main Service | 특정 작업의 완료 여부 확인
IN | AI 인식 결과 수신 | AI Server → Main Service | 객체 인식 결과 보고

### 

</body></html>