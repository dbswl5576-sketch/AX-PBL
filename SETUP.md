# AX-PBL 등록 시스템 — Supabase 설정 가이드

## 📁 파일 구조

```
ax-pbl-registration/
├── index.html      ← 등록 페이지 (메인)
├── lookup.html     ← 조회/수정/삭제 페이지
└── SETUP.md        ← 이 파일 (설정 가이드)
```

---

## 1단계 — Supabase 프로젝트 생성

1. [https://supabase.com](https://supabase.com) 에 접속하여 회원가입 / 로그인
2. **New project** 클릭
3. 프로젝트 이름 입력 (예: `ax-pbl-system`)
4. 데이터베이스 비밀번호 설정 (안전한 곳에 보관)
5. 리전 선택: **Northeast Asia (Seoul)** 권장
6. **Create new project** 클릭 후 약 2분 대기

---

## 2단계 — 데이터베이스 테이블 생성

Supabase 대시보드 → **SQL Editor** → **New query** 에서
아래 SQL을 붙여넣고 **Run** 클릭:

```sql
-- AX-PBL 등록 테이블 생성
CREATE TABLE ax_pbl_registrations (
  id            UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
  name          TEXT         NOT NULL,
  email         TEXT         NOT NULL,
  phone         TEXT         NOT NULL,
  bio           TEXT         NOT NULL,
  password_hash TEXT         NOT NULL,
  created_at    TIMESTAMPTZ  NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ  NOT NULL DEFAULT now()
);

-- 이메일 중복 방지 인덱스 (선택 사항 — 필요시 활성화)
-- CREATE UNIQUE INDEX ax_pbl_email_unique ON ax_pbl_registrations(email);

-- updated_at 자동 갱신 트리거
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_ax_pbl_updated_at
  BEFORE UPDATE ON ax_pbl_registrations
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- Row Level Security 활성화
ALTER TABLE ax_pbl_registrations ENABLE ROW LEVEL SECURITY;

-- RLS 정책: anon 키로 INSERT 허용 (신규 등록)
CREATE POLICY "allow_insert" ON ax_pbl_registrations
  FOR INSERT TO anon WITH CHECK (true);

-- RLS 정책: anon 키로 SELECT 허용 (UUID 기반 조회)
CREATE POLICY "allow_select" ON ax_pbl_registrations
  FOR SELECT TO anon USING (true);

-- RLS 정책: anon 키로 UPDATE 허용 (비밀번호 검증은 앱단에서 처리)
CREATE POLICY "allow_update" ON ax_pbl_registrations
  FOR UPDATE TO anon USING (true);

-- RLS 정책: anon 키로 DELETE 허용
CREATE POLICY "allow_delete" ON ax_pbl_registrations
  FOR DELETE TO anon USING (true);
```

> **보안 참고:** 실제 프로덕션 환경에서는 RLS 정책을 더 엄격하게 설정하거나,
> Supabase Edge Functions를 통해 서버 사이드에서 비밀번호 검증을 수행하는 것을 권장합니다.

---

## 3단계 — API 키 확인

1. Supabase 대시보드 → **Project Settings** → **API**
2. 다음 두 값을 복사:
   - **Project URL**: `https://xxxxxxxxxx.supabase.co`
   - **anon public key**: `eyJhbGci...` (긴 JWT 토큰)

---

## 4단계 — HTML 파일에 설정값 입력

`index.html` 과 `lookup.html` 하단의 스크립트 블록을 수정:

```javascript
// 변경 전
const SUPABASE_URL  = 'https://YOUR_PROJECT_ID.supabase.co';
const SUPABASE_ANON = 'YOUR_ANON_PUBLIC_KEY';

// 변경 후 (실제 값으로 교체)
const SUPABASE_URL  = 'https://abcdefghij.supabase.co';
const SUPABASE_ANON = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...';
```

---

## 5단계 — GitHub Pages 배포 (무료 호스팅)

### 방법 A: GitHub 웹 인터페이스

1. [https://github.com](https://github.com) 에서 새 repository 생성
   - Repository name: `ax-pbl-registration` (또는 원하는 이름)
   - Public 선택
   - **Create repository** 클릭
2. 파일 업로드: `index.html`, `lookup.html`, `SETUP.md`
3. Settings → **Pages** → Source: `main` 브랜치 → **Save**
4. 약 1분 후 `https://<your-username>.github.io/ax-pbl-registration/` 에서 접근 가능

### 방법 B: Git CLI

```bash
git init
git add .
git commit -m "AX-PBL 등록 시스템 초기 배포"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
# GitHub 설정에서 Pages 활성화
```

---

## 데이터베이스 스키마 요약

| 컬럼 | 타입 | 설명 |
|------|------|------|
| `id` | UUID | 기본키 (자동 생성) — 사용자에게 발급 |
| `name` | TEXT | 이름 |
| `email` | TEXT | 이메일 |
| `phone` | TEXT | 전화번호 |
| `bio` | TEXT | 소개 |
| `password_hash` | TEXT | `sha256:salt:hash` 형식으로 저장 |
| `created_at` | TIMESTAMPTZ | 등록 일시 (자동) |
| `updated_at` | TIMESTAMPTZ | 수정 일시 (자동 갱신) |

---

## 동작 흐름

```
[등록 - index.html]
사용자 입력 (이름/이메일/전화/소개/비밀번호)
       ↓
UUID 생성 (client-side crypto)
비밀번호 해싱 (SHA-256 + random salt)
       ↓
Supabase REST API POST → ax_pbl_registrations 테이블 저장
       ↓
UUID 화면 표시 (사용자가 저장해야 함)

[조회/수정 - lookup.html]
UUID + 비밀번호 입력
       ↓
Supabase REST API GET → UUID로 레코드 조회
비밀번호 클라이언트 검증 (salt 추출 후 재해싱 비교)
       ↓
일치 시: 정보 표시 + 수정/삭제 허용
불일치 시: 오류 메시지
```

---

## 데모 모드 (Supabase 미설정 시)

설정 전에도 동작을 확인할 수 있습니다:
- **등록**: `localStorage`에 가상 저장 (브라우저 내 임시)
- **조회**: `localStorage`에서 UUID로 불러오기
- **수정/삭제**: `localStorage` 업데이트

`SUPABASE_URL`에 실제 프로젝트 ID를 입력하면 자동으로 실제 DB 모드로 전환됩니다.

---

## 향후 확장 고려사항

- **이메일 중복 검사**: `email` 컬럼에 UNIQUE 제약 추가
- **관리자 페이지**: Supabase Dashboard에서 직접 테이블 조회/수정 가능
- **이메일 알림**: Supabase Edge Functions + Resend/SendGrid 연동
- **서버 사이드 비밀번호 검증**: Edge Function으로 보안 강화
- **bcrypt 해싱**: Node.js 환경의 Edge Function에서 `bcryptjs` 사용 권장

---

*문의: 담당자에게 연락하세요.*
