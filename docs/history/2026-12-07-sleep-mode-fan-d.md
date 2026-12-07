# 취침모드 스크립트에 Fan - D 끄기 추가

- 작업일: 2026-12-07 (Asia/Seoul)
- 상태: 완료 — HA UI 저장·새로고침 확인 / 실제 스크립트 일괄 실행 미확인
- 운영 적용: 적용 — 2026-12-07 에이전트가 HA UI 스크립트 편집기에서 저장
- 대상 환경과 버전: Home Assistant UI 스크립트 `취침모드`(`script.unknown_3`, 편집 경로 `/config/script/edit/unknown_3`, 레이블 `matter_bridge`), 개발방 `Fan - D`(`switch.fan_d`, TP-Link Smart Home)
- 관련 기록: [보관 폴더](../../config/scripts/sleep-mode/README.md)

## 목적과 관찰

사용자 요청:
1. `취침모드` 스크립트에 `Fan - D` 끄기 액션을 추가한다.
2. 대시보드에서 현재 켜져 있던 `Fan - D`를 즉시 끈다.

기존 `취침모드` 스크립트 확인 결과, 거실·개발방 조명 5개 끄기(`Smart Bulb - L`, `Light`, `Light Strap`, `Light - D`, `Smart Bulb - D`)와 `Multi Plug - M` 켜기까지 6개 액션이 등록돼 있었고 `Fan - D`는 빠져 있었다.

## 변경과 선택 이유

| 파일 | 변경 |
| --- | --- |
| [sleep-mode/script.yaml](../../config/scripts/sleep-mode/script.yaml) | 기존 6개 액션 뒤에 `switch.turn_off` (`target.entity_id: switch.fan_d`) 추가 |
| [sleep-mode/history/2026-12-07-before-fan-d.yaml](../../config/scripts/sleep-mode/history/2026-12-07-before-fan-d.yaml) | 수정 직전 HAOS 운영 YAML 보관 |
| [sleep-mode/README.md](../../config/scripts/sleep-mode/README.md) | 스크립트 구조, 적용 위치, 복구 방법 정리 |
| [config/README.md](../../config/README.md) | `sleep-mode` 스크립트 보관 경로 연결 |

- `Fan - D`(TP-Link Smart Home) 기기에는 주 전원 스위치 외에 `LED`, `자동 꺼짐 기능 활성화됨`, `자동 업데이트 활성화됨` 등 보조 스위치 엔티티가 함께 있다. `device_id`를 통째로 끄면 보조 스위치 설정까지 꺼질 위험이 있어, 주 전원 엔티티인 `entity_id: switch.fan_d`만 지정했다.
- 별도 요청에 따라 `/dashboard-gg/0`의 `Dev Room`에서 `Fan - D`만 단독으로 전환해 `켜짐` → `꺼짐` 상태 변경을 확인했다.

## 검증

| 확인 항목 | 수행 방법 / 명령 | 결과와 근거 |
| --- | --- | --- |
| 로컬 문법·정적 검증 | `ruby -ryaml -e 'YAML.load_file("config/scripts/sleep-mode/script.yaml")'` | 통과: `alias: 취침모드`, 액션 7개(마지막 `switch.turn_off` → `switch.fan_d`) 확인 |
| HA UI 저장 | Chrome HA 스크립트 편집기(`/config/script/edit/unknown_3`)에서 저장 후 페이지 새로고침 | 통과: 오류 없이 저장되었고 새로고침 후 `끄기 Fan - D` 유지 확인 |
| Home Assistant 구성 검사 | — | 미실행 (UI 저장 시 HA가 스크립트 스키마 검사) |
| 실제 시나리오 동작 | `Fan - D` 단독 끄기: `/dashboard-gg/0`에서 전환 확인 / `취침모드` 전체 실행: 미실행 | `Fan - D` 단독 `꺼짐` 전환 확인. `취침모드` 전체 실행은 다른 조명·플러그에 영향이 있어 실행하지 않음 |

## 운영 반영과 복구

- 적용: 2026-12-07, HA UI 스크립트 편집기(`/config/script/edit/unknown_3`)에서 `끄기 Fan - D` 추가 후 저장. HA 재시작 없음.
- 복구: 같은 편집기에서 [수정 전 설정](../../config/scripts/sleep-mode/history/2026-12-07-before-fan-d.yaml)으로 교체해 저장하면 `Fan - D` 추가 전 상태로 돌아간다.

## 미해결과 다음 작업

- 다음 취침 시 실제 `취침모드` 실행 때 `Fan - D`가 함께 꺼지는지 확인한다.
