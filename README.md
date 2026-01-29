# Myheng Scrapper

Playwright 기반 무한 스크롤 크롤러 + Google Sheets 연동

## 설치

```bash
# 의존성 설치
uv sync

# Playwright 브라우저 설치
uv run python -m playwright install chromium
```

## Google Sheets 설정

1. [Google Cloud Console](https://console.cloud.google.com/)에서 프로젝트 생성
2. Google Sheets API 활성화
3. Service Account 생성 후 JSON 키 다운로드
4. 스프레드시트에서 Service Account 이메일에 편집자 권한 부여

## 설정

```bash
cp config.example.ini config.ini
```

`config.ini` 수정:
- `[target]` url: 크롤링할 페이지 URL
- `[scrape]` item_selector: 아이템 카드 CSS 셀렉터
- `[fields]`: 추출할 필드명 = CSS 셀렉터 (link/url 포함 시 href 추출)
- `[sheets]`: 스프레드시트 ID, 시트명
- `[auth]`: Service Account JSON 경로

## 실행

```bash
uv run python -m app.cli run --config config.ini
```

## 디버그 모드

`config.ini`에서:
```ini
[debug]
enabled = true
```

- headless=false 강제
- 스크린샷 저장 (debug_output/)
- 상세 로그 파일 생성

## 트러블슈팅

**Playwright 설치 오류**
```bash
uv run python -m playwright install-deps
uv run python -m playwright install chromium
```

**Sheets 권한 오류**
- Service Account 이메일이 스프레드시트에 편집자로 추가되었는지 확인
- API가 활성화되었는지 확인

**셀렉터 미작동**
- debug=true로 스크린샷 확인
- 브라우저 DevTools에서 셀렉터 테스트


## 대한행정사회 행정사 목록 스크래퍼

대한행정사회(https://daaa.or.kr) 사이트에서 전체 행정사 목록을 추출합니다.

### 실행

```bash
# 가상환경 활성화 및 스크래퍼 실행
source .venv/bin/activate && python -m app.daaa_scraper
```

### 출력 파일

| 파일 | 설명 |
|------|------|
| `output/daaa_행정사_list_YYYYMMDD_HHMMSS.csv` | 전체 데이터 (원본) |
| `output/daaa_행정사_공유용.csv` | 공유용 포맷 |

### 공유용 포맷 변환

스크래핑 후 공유용 포맷으로 변환:

```bash
source .venv/bin/activate && python << 'EOF'
import csv
import re
from pathlib import Path

# 가장 최근 파일 찾기
input_files = sorted(Path("output").glob("daaa_행정사_list_*.csv"), reverse=True)
if not input_files:
    print("원본 파일이 없습니다. 먼저 스크래퍼를 실행하세요.")
    exit(1)

input_file = input_files[0]
output_file = Path("output/daaa_행정사_공유용.csv")

def parse_address(addr: str) -> str:
    if not addr or addr == "비공개":
        return ""
    addr = re.sub(r'^\(\d{5}\)\s*', '', addr.strip())
    parts = addr.split()
    if len(parts) >= 2:
        return f"{parts[0]} {parts[1]}"
    return parts[0] if parts else ""

rows = []
with open(input_file, "r", encoding="utf-8-sig") as f:
    reader = csv.DictReader(f)
    for row in reader:
        rows.append({
            "이름": row.get("name", ""),
            "전화번호": row.get("phone", "").strip() if row.get("phone") and row.get("phone") != "비공개" else "",
            "주소": parse_address(row.get("address", "")),
            "홈페이지": row.get("website", "").strip() if row.get("website") and row.get("website") != "비공개" else "",
        })

with open(output_file, "w", newline="", encoding="utf-8-sig") as f:
    writer = csv.DictWriter(f, fieldnames=["이름", "전화번호", "주소", "홈페이지"])
    writer.writeheader()
    writer.writerows(rows)

print(f"변환 완료: {len(rows)}건 -> {output_file}")
EOF
```

### 공유용 포맷 컬럼

| 컬럼 | 설명 | 예시 |
|------|------|------|
| 이름 | 행정사 이름 | 김동균 |
| 전화번호 | 연락처 | 061-683-1012 |
| 주소 | 시도 시군구 | 전남 여수시 |
| 홈페이지 | 웹사이트/블로그 | blog.naver.com/xxx |

