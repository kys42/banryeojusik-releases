<div align="center">

# 반려주식

### 매일 키우고 확인하는 내 반려주식들

보유 종목은 통통 튀는 슬라임이 되고,<br>
오늘의 수익률은 농장의 날씨가 돼요.

[웹에서 만나보기](https://banryeojusik-dev.kimhighstar.workers.dev) · [Mac Preview 다운로드](https://github.com/kys42/banryeojusik-releases/releases/tag/v0.2.3-preview.1)

![macOS 12+](https://img.shields.io/badge/macOS-12%2B-20242a?style=flat-square&logo=apple&logoColor=white)
![Apple Silicon + Intel](https://img.shields.io/badge/Mac-Apple%20Silicon%20%2B%20Intel-74c947?style=flat-square)
![Preview](https://img.shields.io/badge/release-Preview-f2b84b?style=flat-square)

</div>

---

## 숫자 대신, 오늘의 분위기로

반려주식은 주식 포트폴리오를 작은 픽셀 농장으로 바꿔 보여주는 macOS 메뉴바 앱이에요.

- 보유 종목마다 개성 있는 슬라임이 농장을 돌아다녀요.
- 오른 종목은 신나게 뛰고, 내린 종목은 시무룩하거나 눈물을 흘려요.
- 포트폴리오의 하루는 햇살, 파티, 소나기와 번개 같은 농장 날씨로 표현돼요.
- 메뉴바 아이콘을 누르면 별도 대시보드를 찾아갈 필요 없이 바로 확인할 수 있어요.
- 포트폴리오 원본은 로컬 기기를 중심으로 관리해요.

## Mac 앱 받기

현재 공개 버전은 기능을 미리 체험하는 **Developer ID 미공증 Preview**예요.

| 항목 | 내용 |
| --- | --- |
| 최신 Preview | `0.2.3-preview.1` |
| 지원 환경 | macOS 12 Monterey 이상 |
| 지원 Mac | Apple Silicon 및 Intel |
| 패키지 | Universal DMG |
| 서명 상태 | ad-hoc signed, not notarized |

**[macOS Universal DMG 다운로드](https://github.com/kys42/banryeojusik-releases/releases/tag/v0.2.3-preview.1)**

## Preview 설치 방법

1. Release 페이지에서 `.dmg` 파일을 내려받아 열어요.
2. `반려주식.app`을 `Applications` 폴더로 옮겨요.
3. 앱을 한 번 실행해요.
4. macOS가 차단하면 `시스템 설정 → 개인정보 보호 및 보안`에서 반려주식의 **그래도 열기**를 선택해요.

Gatekeeper 전체를 비활성화할 필요는 없어요. Developer ID 서명과 Apple 공증이 완료되면 별도 허용 단계가 필요 없는 정식 릴리스로 교체할 예정이에요.

## 파일 무결성 확인

Release에 함께 첨부된 `SHA256SUMS.txt`와 다운로드한 DMG의 값을 비교할 수 있어요.

```bash
shasum -a 256 banryeojusik-0.2.3-macos-universal-preview.dmg
```

현재 Preview의 SHA-256:

```text
fdc6051959a071ef49cac61701c216fbaa07d0ee4d1400f19edbaf4ecee51cda
```

## 이 저장소에 관하여

이곳은 반려주식의 공개 배포 전용 저장소예요. 애플리케이션 소스 코드나 사용자 데이터는 포함하지 않고 아래 자료만 버전별로 관리해요.

- macOS 설치 파일
- SHA-256 체크섬
- 릴리스 노트
- 설치 및 업데이트 안내

새 버전은 기존 파일을 덮어쓰지 않고 별도의 Release로 보존해요.

---

반려주식은 투자 판단이나 매매를 권유하는 서비스가 아니며, 표시되는 정보는 실제 금융기관의 거래 내역을 대신하지 않아요.

© 2026 반려주식. All rights reserved.
