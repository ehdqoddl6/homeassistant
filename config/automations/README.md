# 자동화 기록

자동화를 작성하거나 수정할 때 주제별 폴더에 YAML과 README를 함께 보관한다.
후속 수정은 같은 폴더에서 관리하고, 날짜별 작업 기록은 `docs/history/`에 누적한다.

| 폴더 | 내용 | 상태 |
| --- | --- | --- |
| [elevator-call-tts/](elevator-call-tts/README.md) | 엘리베이터 호출 버튼 누르면 음성 안내 | 2026-11-27 button 트리거 수정·HA 저장 / 실제 발화 확인 (사용자) |
| [dehumidifier-auto-off/](dehumidifier-auto-off/README.md) | 제습기 켜짐 2시간 후 자동 끄기 | 기존 자동화 사용 중 (사용자 확인), 로컬 보관·정적 검증 완료 / 에이전트 미적용 |
| [device-state-tts/](device-state-tts/README.md) | 제습기·선풍기·환풍기 상태 TTS 알림 통합 | 운영 사용 중, 2026-11-20 환풍기 엔티티 교체 / 환기 음성 확인 완료 (사용자 확인) |
| [air-quality-ventilation-tts/](air-quality-ventilation-tts/README.md) | 안방 초미세먼지 높을 때 환기 음성 안내 | 2026-11-20 HA UI에 새로 저장 / 실제 발화 미확인 |
| [ventilation-auto-off/](ventilation-auto-off/README.md) | 거실 환풍기 켜짐 2시간 후 자동 끄기 | 운영 사용 중, 2026-11-20 환풍기 엔티티 교체·저장 / 2시간 동작 미확인 |
| [morning-briefing/](morning-briefing/README.md) | 날씨·일정·시장 아침 브리핑 (2026-11-27 일요일 브리핑 통합, 매일 실행) | 2026-11-21 HA 적용본 사용 중 / 통합본 로컬 작성·HA 미적용 |
| [sunday-briefing/](sunday-briefing/README.md) | 일요일 브리핑 이력 보관 | 2026-11-27 아침 브리핑으로 통합. HA 적용 시 비활성화 대상 |
| [lg-washer-tts/](lg-washer-tts/README.md) | LG 세탁기 완료 30분·20분·10분·5분 전·완료 TTS 알림 통합 | 2026-12-07 5분 전 트리거 추가·HA UI 저장 완료 / 5분 전 실제 발화 미확인 |

## 보관 규칙

- 각 폴더의 README에 목적, 파일 설명, 적용 위치와 include 관계, 확인된 엔티티, 검증·운영 적용 상태를 적는다.
- 엔티티나 동작 전제가 미확인인 초안은 `*.example.yaml`로 구분한다.
- 날짜별 기록은 [작업 양식](../../docs/templates/change.md)을 바탕으로 `docs/history/YYYY-MM-DD-주제.md`에 작성한다.
- 해당 폴더의 README와 [전체 히스토리](../../docs/history/README.md)에서 같은 기록을 연결한다.
- 폴더 생성이나 YAML 저장을 운영 적용으로 취급하지 않는다.

현재 파일은 UI의 단일 자동화 YAML 편집기에 넣는 형태로 보관한다.
이 디렉터리를 읽는 상위 `configuration.yaml`이나 `!include`는 없으며, 폴더 전체를 자동으로 로드하지 않는다.
파일 기반 관리가 확인되면 해당 환경의 기존 include 구조와 목록 형식에 맞춰 별도로 연결한다.
