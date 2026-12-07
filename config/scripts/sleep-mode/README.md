# 취침모드

취침 시 거실·개발방 조명과 스위치를 끄고 안방 멀티플러그(`Multi Plug - M`)를 켜는 스크립트다.
2026-12-07 개발방 선풍기 플러그 `Fan - D`(`switch.fan_d`) 끄기 액션을 추가해 HA UI에 반영했다.

## 파일과 적용

| 파일 | 용도 | 상태 |
| --- | --- | --- |
| [script.yaml](script.yaml) | `Fan - D` 끄기가 포함된 취침모드 스크립트 | 2026-12-07 HA UI(`/config/script/edit/unknown_3`) 저장·새로고침 확인 / 실제 스크립트 실행 미확인 |
| [history/2026-12-07-before-fan-d.yaml](history/2026-12-07-before-fan-d.yaml) | `Fan - D` 추가 직전 HAOS 운영 YAML | 비교·복구용 보관본 |

- UI의 **단일 스크립트 YAML 편집기**(`/config/script/edit/unknown_3`, 엔티티 ID `script.unknown_3`, 레이블 `matter_bridge`)에 넣는 형태다.
- 저장소에서 읽는 상위 include는 없으며 서버와 직접 연결되어 있지 않다.

## 동작 요약

시각 편집기 기준 시퀀스 순서:
1. `Smart Bulb - L` 끄기 (`light.turn_off`)
2. `Light` 끄기 (`switch.turn_off`)
3. `Light Strap` 끄기 (`light.turn_off`)
4. `Light - D` 끄기 (`switch.turn_off`)
5. `Smart Bulb - D` 끄기 (`light.turn_off`)
6. `Multi Plug - M` 켜기 (`switch.turn_on`)
7. `Fan - D` 끄기 (`switch.turn_off`, `entity_id: switch.fan_d`)

- `Fan - D`(TP-Link Smart Home)는 주 전원 스위치 외에 `LED`, `자동 꺼짐 기능 활성화됨`, `자동 업데이트 활성화됨` 등 보조 스위치 엔티티가 함께 노출된다. `device_id` 전체를 끄면 보조 스위치까지 꺼질 수 있어 `entity_id: switch.fan_d`만 대상으로 지정했다.

## 검증과 복구

- 2026-12-07 로컬 Ruby YAML 파싱 검증 통과, HA UI 저장 후 페이지 새로고침으로 `끄기 Fan - D` 유지 확인.
- 실제 `취침모드` 스크립트 실행은 다른 조명·플러그까지 제어되므로 수행하지 않았다(미실행).
- 복구: `/config/script/edit/unknown_3` YAML 편집기에서 [history/2026-12-07-before-fan-d.yaml](history/2026-12-07-before-fan-d.yaml)로 교체해 저장한다.

## 히스토리

| 날짜 | 기록 | 상태 |
| --- | --- | --- |
| 2026-12-07 | [취침모드 스크립트에 Fan - D 끄기 추가](../../../docs/history/2026-12-07-sleep-mode-fan-d.md) | HA UI 저장·새로고침 확인 / 실제 스크립트 실행 미확인 |
