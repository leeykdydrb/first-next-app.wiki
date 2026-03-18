## 데이터 흐름
![dataFlowSequenceDiagram.drawio.svg](uploads/8705a751c1bb635de252d101a44686d1/dataFlowSequenceDiagram.drawio.svg)
## 주요 API 엔드포인트
### 사용자 관리
- GET /api/user - 사용자 목록 조회
- POST /api/user - 사용자 생성
- GET /api/user/[id] - 사용자 상세 조회
- PUT /api/user/[id] - 사용자 수정
- DELETE /api/user/[id] - 사용자 삭제
### 역할 관리
- GET /api/role - 역할 목록 조회
- POST /api/role - 역할 생성
- GET /api/role/[id] - 역할 상세 조회
- PUT /api/role/[id] - 역할 수정
- DELETE /api/role/[id] - 역할 삭제
### 권한 관리
- GET /api/permission - 권한 목록 조회
- POST /api/permission - 권한 생성
- GET /api/permission/[id] - 권한 상세 조회
- PUT /api/permission/[id] - 권한 수정
- DELETE /api/permission/[id] - 권한 삭제
### 코드 관리
- GET /api/code-group - 코드 그룹 목록 조회
- POST /api/code-group - 코드 그룹 생성
- PUT /api/code-group/[id] - 코드 그룹 수정
- DELETE /api/code-group/[id] - 코드 그룹 삭제
- GET /api/code - 코드 목록 조회
- POST /api/code - 코드 생성
- PUT /api/code/[id] - 코드 수정
- DELETE /api/code/[id] - 코드 삭제
### 메뉴 관리
- GET /api/menu - 메뉴 목록 조회 (권한 기반 필터링)
- POST /api/menu - 메뉴 생성
- PUT /api/menu/[id] - 메뉴 수정
- DELETE /api/menu/[id] - 메뉴 삭제

## 특징
### 보안
- 인증 필수: 모든 API에 인증 가드 적용
  - withAuthGuard: 기본 인증 체크
  - withPermissionGuard: 세분화된 권한 체크
- 권한 기반 접근: 세분화된 권한으로 API 접근 제어
- 입력 검증: 필수값, 형식, 중복 체크
### 확장성
- RESTful 설계: HTTP 메서드와 리소스 기반 URL 구조
- 타입 안전성: TypeScript 기반 타입 정의
- 일관된 응답 형식
```typescript
{
  success: boolean;
  message: string;
  data: T | null;
}
```