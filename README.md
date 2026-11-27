# 구형 모델 v6.3 묶음

| 파일 | 하는 일 | 실행 |
|---|---|---|
| `field_net_v6_3.py` | v6.3 모델 본체 + MLP와 비교 실험 (퍼짐 4/8/12번) | `python field_net_v6_3.py` |
| `test_v6_3_ablation.py` | 빼기 실험: MLP + 세 가지 변화를 하나씩 뺀 모델, 총 4개 | `python test_v6_3_ablation.py` |
| `replay.py` | 학습된 구가 숫자를 볼 때 신호가 퍼지는 모습을 3D로 재생하는 HTML 생성 | `python replay.py` |
| `v6_3_결과.txt` | 이미 돌린 v6.3 결과 기록 | – |
| `빼기실험_결과.txt` | 이미 돌린 빼기 실험 결과 표 | – |

실험 두 개 모두 끝나면 이번 실행 결과를 표로 정리해서 맨 마지막에 보여 주고, `result_v6_3.txt` / `result_ablation_v6_3.txt` 파일로도 저장해요.

## 3D 재생 보기
1. 이 폴더에서 `python replay.py` 실행 (처음엔 학습 때문에 몇 분 걸림, 이후엔 저장된 `.pt`를 불러와서 바로 끝남)
2. 폴더에 생긴 `sphere_replay_v6_3.html`을 더블클릭 → 브라우저에서 열림
3. 숫자 버튼으로 바꾸고, 마우스로 드래그하면 구가 돌아감

## 다른 버전 재생
`replay.py` 맨 위 두 줄만 바꾸면 됨:
```python
VERSION = 'v6_3'   # 'v6_2'나 앞으로 나올 'v6_4'로 바꾸기 (field_net_v6_4.py가 같은 폴더에 있어야 함)
STEPS = 4          # 퍼짐 횟수
```
