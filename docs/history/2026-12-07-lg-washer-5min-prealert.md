# 세탁기 완료 5분 전 TTS 알림 추가

- 작업일: 2026-12-07 (Asia/Seoul)
- 상태: 완료 — HA UI 저장·새로고침 확인 / 실제 5분 전 발화 미확인
- 운영 적용: 적용 — 2026-12-07 에이전트가 HA UI YAML 편집기에서 저장
- 대상 환경과 버전: Home Assistant UI 자동화 `세탁기 완료 전·완료 TTS 알림`(`automation.setaggi_wanryo_10bun_jeon_tts_alrim`, 편집 ID `1791118158972`). 현재 HA 버전은 이번 작업에서 미확인
- 관련 기록: [세탁기 완료 전·완료 알림 통합](2026-11-01-lg-washer-prealerts.md), [보관 폴더](../../config/automations/lg-washer-tts/README.md)

## 목적과 관찰

사용자 요청: 현재 10분 간격(30분·20분·10분 전)으로 설정된 세탁기 완료 전 TTS 알림에 **마지막 5분 전** 알림을 추가하고 HAOS에 반영한다.

HA UI(`/config/automation/edit/1791118158972`) 확인 결과, 2026-11-01 작성한 30·20·10분 전 + 완료 통합본이 이미 HAOS에 적용·활성화되어 있었고(최근 트리거 2026-12-03), 기존 단독 완료 자동화(`automation.setaggi_wanryo_tts_alrim`)는 비활성화 상태였다.

## 변경과 선택 이유

| 파일 | 변경 |
| --- | --- |
| [lg-washer-tts/automation.yaml](../../config/automations/lg-washer-tts/automation.yaml) | `sensor.setaggi_remaining_time` 기준 `offset: "-00:05:00"`, `id: "5"` 시간 트리거 추가 및 `description` 갱신 |
| [lg-washer-tts/history/2026-12-07-before-5min.yaml](../../config/automations/lg-washer-tts/history/2026-12-07-before-5min.yaml) | 수정 직전 HAOS 운영 YAML 보관 |
| [lg-washer-tts/README.md](../../config/automations/lg-washer-tts/README.md) | 5분 전 트리거 설명, HA 적용 상태, 복구 방법과 히스토리 링크 갱신 |

- 기존 TTS 메시지 템플릿이 `trigger.id`를 그대로 읽어 `'세탁이 약 ' ~ trigger.id ~ '분 후에 완료됩니다.'`를 생성하므로, `id: "5"` 트리거만 추가하면 별도 분기 없이 `"세탁이 약 5분 후에 완료됩니다."`로 동작한다.
- UI 단일 자동화 YAML 편집기 구조를 유지했고 `mode: single`·출력 대상(`tts.google_ai_tts` → `media_player.geosil`, 음성 `Leda`)·`cache: true`는 그대로 뒀다.

## 검증

| 확인 항목 | 수행 방법 / 명령 | 결과와 근거 |
| --- | --- | --- |
| 로컬 문법·정적 검증 | `ruby -ryaml -e 'YAML.load_file("config/automations/lg-washer-tts/automation.yaml")'` | 통과: `alias`와 트리거 ID 5개(`30,20,10,5,complete`) 확인 |
| HA UI 저장 | Chrome HA YAML 편집기(`/config/automation/edit/1791118158972`)에서 교체 저장 → 시각 편집기 전환 및 페이지 새로고침 | 통과: 오류 없이 저장되었고 새로고침 후 트리거 5개(`-00:30:00`, `-00:20:00`, `-00:10:00`, `-00:05:00`, `event.setaggi_notification`)와 수정된 설명이 유지됨 |
| Home Assistant 구성 검사 | — | 미실행 (UI 저장 시 HA가 자동화 스키마 검사) |
| 실제 시나리오 동작 | — | 미실행 (실제 세탁 진행 중 5분 전 시점 발화는 다음 세탁 시 확인 필요) |

## 운영 반영과 복구

- 적용: 2026-12-07, HA UI 자동화 편집기(`/config/automation/edit/1791118158972`)에서 YAML 전체 교체 후 저장. HA 재시작 없음.
- 복구: 같은 편집기에서 [수정 전 설정](../../config/automations/lg-washer-tts/history/2026-12-07-before-5min.yaml)으로 교체해 저장하면 30·20·10분 전 + 완료 상태로 돌아간다.

## 미해결과 다음 작업

- 다음 세탁 시 5분 전(`"세탁이 약 5분 후에 완료됩니다."`) 음성 안내가 정상 발화하는지 확인한다.
- 기존에 미적용으로 기록됐던 나머지 스크립트(`날씨 알려줘`, `원달러 환율 알려줘`, `평내호평역 지하철 알려줘`)와 `new 아침 브리핑`은 사용자 요청에 따라 이번 작업에서 변경하지 않았다.
