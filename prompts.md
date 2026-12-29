# 테스트에 쓴 프롬프트

시드는 모두 42입니다.

## 공통 문장 (모든 프롬프트 앞에 붙음)
```
The reference image is a stick-figure pose guide. Draw one person with exactly the same body pose, limb positions, head direction and framing. Do not draw the colored lines or dots.
```

## 프롬프트 A
```
A photorealistic full-body photo of an adult astronaut in a white space suit on the surface of the moon, black sky, hard sunlight from the left.
```

## 프롬프트 B
```
A photorealistic full-body photo of an adult man in a navy blue business suit and leather shoes in a bright modern office, soft window light from the right.
```

## 프롬프트 C (A 뒤에 덧붙임)
```
The astronaut sits low with legs crossed, both arms straight down at the sides, palms resting flat on the ground beside the hips, looking toward the left side of the picture.
```

## 프롬프트 D (A 뒤에 덧붙임)
```
The astronaut squats deeply on both feet, body seen from the side facing left, both arms reaching straight down with fingertips touching the ground, face turned to the camera.
```

## 조합
| 결과 | 포즈 | 프롬프트 | 비교 목적 |
|---|---|---|---|
| output_01 | pose_01 | A | 기준 |
| output_02 | pose_02 | A | 다른 포즈, 같은 프롬프트 |
| output_03 | pose_01 | B | 같은 포즈, 다른 프롬프트 |
| output_04 | pose_01 | C | 자세 설명을 더한 효과 (01과 비교) |
| output_05 | pose_02 | D | 자세 설명을 더한 효과 (02와 비교) |
