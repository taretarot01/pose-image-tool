# 원하는 포즈로 이미지 만드는 도구

## 도구 설명
- 참조 사진의 관절 위치를 `OpenposeDetector`로 뽑아 뼈대 그림을 만듭니다.
- 뼈대 그림을 ComfyUI의 `ReferenceLatent`로 FLUX.2-klein 4B(GGUF Q4)에 참조 이미지로 넣어, 같은 자세의 새 그림을 만듭니다.
- ControlNet과 LoRA는 사용하지 않았습니다.
- 설정: 4스텝, cfg 1.0, euler/simple, 시드 42. 해상도는 넓이를 1024×1024에 맞추고 참조 사진의 비율을 따랐습니다.

## 사용법
1. `pose_tool.ipynb`를 Colab에서 열고 런타임을 T4 GPU로 바꿉니다.
2. 전신이 보이는 사진 2장을 `ref_01.jpg`, `ref_02.jpg`로 `/content`에 올립니다.
3. 셀을 위에서부터 실행합니다.
4. `samples/`에서 뼈대 그림과 결과 이미지를 확인합니다.

## 테스트 결과
| 결과 | 포즈 | 프롬프트 | 관찰 |
|---|---|---|---|
| output_01 | 1 (바닥 가까이 앉음) | A (우주인) | 낮게 앉은 자세는 비슷하지만 바닥을 짚던 손이 앞으로 모였습니다. |
| output_02 | 2 (쪼그려 앉음) | A (우주인) | 옆모습, 접은 다리, 카메라를 보는 얼굴은 맞지만 손을 들어 올렸습니다. |
| output_03 | 1 | B (정장) | 다리를 꼰 모습은 비슷하지만 손이 무릎 위에 있고, 요청하지 않은 의자와 사람이 생겼습니다. |
| output_04 | 1 | C (A + 자세 설명) | 다리 꼬기와 시선이 더 비슷해졌습니다. 양손을 모두 바닥에 두지는 않았습니다. |
| output_05 | 2 | D (A + 자세 설명) | 양손 끝이 바닥에 닿아 참조 사진과 가장 비슷했습니다. |

## 결과 비교
| 번호 | 참조 사진 | 뼈대 | 결과 |
|---|---|---|---|
| 01 | <img src="samples/ref_01.jpg" width="200"> | <img src="samples/pose_01.png" width="200"> | <img src="samples/output_01.png" width="200"> |
| 02 | <img src="samples/ref_02.jpg" width="200"> | <img src="samples/pose_02.png" width="200"> | <img src="samples/output_02.png" width="200"> |
| 03 | <img src="samples/ref_01.jpg" width="200"> | <img src="samples/pose_01.png" width="200"> | <img src="samples/output_03.png" width="200"> |
| 04 | <img src="samples/ref_01.jpg" width="200"> | <img src="samples/pose_01.png" width="200"> | <img src="samples/output_04.png" width="200"> |
| 05 | <img src="samples/ref_02.jpg" width="200"> | <img src="samples/pose_02.png" width="200"> | <img src="samples/output_05.png" width="200"> |

## 한계
- 참조 이미지 방식은 관절 위치를 그대로 고정하지 않아, 뼈대만으로는 손과 팔 위치가 자주 달라졌습니다.
- 뼈대에서 가려진 팔 일부가 빠졌습니다.
- 자세를 말로 덧붙이면 나아졌지만, 사진마다 설명을 직접 써야 합니다.
- 참조 사진의 받침대(상자, 스케이트보드)는 뼈대에 없어 결과에 반영되지 않았습니다.
- output_05는 달 위인데 헬멧이 없습니다.

## 참조 사진 출처
- `samples/ref_01.jpg`, `samples/ref_02.jpg`: [Pexels](https://www.pexels.com/) ([라이선스](https://www.pexels.com/license/))
