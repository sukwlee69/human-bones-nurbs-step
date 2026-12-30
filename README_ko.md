# 사람 뼈 NURBS STEP 솔리드

사람 뼈 209개를 CAD 에서 바로 열 수 있는 닫힌 NURBS 솔리드로 만든 STEP 파일 모음입니다. 판 번호 v1.0.0.

![제자리에 놓은 뼈](preview/skeleton.png)

## 왜 쓸 만한가

뼈 모델은 보통 삼각형 수천 개짜리 메시로 나와 있습니다. 여기 있는 뼈는 매끈한 면 몇 장으로 된 솔리드입니다. 면 수의 가운데 값은 4장이고, 209개 가운데 183개가 6장 이하입니다. 그래서 면을 고르고, 평면으로 자르고, 곡면을 Offset 하고, 다른 부품에서 뼈 모양을 빼내기가 쉽습니다.

![대표 뼈 넷, 면마다 다른 색](preview/samples.png)

## 들어 있는 것

- 뼈 209개, 뼈마다 STEP 파일 하나, 모두 596 MB
- 면 수는 가운데 값 4장, 가장 많은 것 50장 (나비뼈)
- 파일마다 닫힌 유효한 솔리드 하나. 복장뼈만 셋(자루 · 몸통 · 칼돌기)입니다
- 원본 스캔의 꼭짓점은 아래 한계에 적은 작은 조각을 빼고 모두 곡면에서 0.5 mm 안에 있습니다 (뼈마다 값은 `bones.csv`)
- 단위는 mm 입니다. 모든 뼈가 같은 좌표를 쓰므로 함께 열면 제자리에 놓입니다

| 자리 | 내용 |
|---|---|
| `step/` | 뼈마다 STEP 파일 하나 (AP214) |
| `bones.csv` | 파일, 번호, 영문 · 한글 이름, 솔리드 수, 면 수, 스캔 거리, 크기, 부피, 원본 |
| `preview/` | 그림 |
| `NOTICE` | 원본 자료의 출처 표시 |

파일 이름은 `FJ3394_Sphenoid_bone.step` 처럼 BodyParts3D 파일 번호와 영문 이름입니다. CAD 에서 열면 부품 이름에도 같은 영문 이름이 보입니다. 귓속뼈는 BodyParts3D 번호가 없어 FMA(해부학 용어 체계) 번호로 시작합니다. 복장뼈 파일은 세 부분의 번호를 모두 답니다. 한글 이름은 `bones.csv` 에 있습니다.

<details><summary>그림 더 보기</summary>

![머리뼈](preview/skull.png)
![척추와 갈비뼈](preview/spine_ribs.png)
![왼손](preview/hand.png)
![왼발](preview/foot.png)

</details>

## 쓰는 법

1. `step/` 에서 필요한 파일을 받거나, Releases 에서 전체 묶음을 받습니다.
2. STEP 을 읽는 CAD 프로그램(FreeCAD, CATIA, SolidWorks, NX, Fusion, Onshape 등)에서 엽니다. 저희는 FreeCAD 1.0 에서 확인했습니다.
3. 여러 뼈를 함께 보려면 한 문서에 불러오고 옮기지 않으면 됩니다.

## 한계

- 이와 연골은 들어 있지 않습니다.
- 작은 굴곡은 뭉개질 수 있습니다.
- 원본 메시에서 본체와 떨어졌거나 실처럼 매달린 작은 조각은 뺐습니다 (뼈 7개: 왼쪽 새끼발가락 끝마디 마디뼈, 오른쪽 새끼발가락 끝마디 마디뼈, 벌집뼈, 이마뼈, 왼쪽 마루뼈, 복장뼈, 오른쪽 마루뼈). 0.5 mm 는 이 조각을 세지 않은 값입니다.
- 원본 메시가 성긴 뼈가 있습니다. 뼈 모양은 원본 메시보다 자세할 수 없습니다.
- 면은 대부분 매끈하게 이어지지만 곡률까지 이어지지는 않습니다(G2 아님). 날카로운 능선은 날카로운 그대로입니다.
- 꼬리뼈는 원본처럼 엉치뼈 파일(`FJ3393_Sacrum.step`)에 붙어 있습니다.
- 오른쪽 망치뼈 · 모루뼈 · 등자뼈는 왼쪽 것을 거울로 옮긴 것이며, 따로 스캔한 것이 아닙니다.
- 귓속뼈는 다른 뼈와 다른 사람의 것이고, 자리를 맞춰 옮겨 놓았습니다.
- 어른 남성 한 사람의 몸입니다. 사람마다 다른 뼈 모양은 나타내지 않습니다.

연구 · 교육 · 설계 연습용입니다. 진단 · 치료 · 수술에는 쓰지 마십시오.

## 원본과 출처

- 뼈 203개: "BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International". 원본 자료: https://dbarchive.biosciencedbc.jp/en/bodyparts3d/
- 귓속뼈 6개: Sieber D. M. 외, *The OpenEar library of 3D models of the human temporal bone based on computed tomography and micro-slicing*, 2019, https://doi.org/10.5281/zenodo.1473724, CC BY 4.0

원본 메시를 NURBS 솔리드로 바꾸었습니다. 원본을 만든 곳이 이 자료를 보증하는 것은 아닙니다.

## 이용 조건

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ko). 출처를 적고, 고친 것을 나눌 때 같은 조건으로 내면 상업적으로도 자유롭게 쓰고 고치고 나눌 수 있습니다.

출처 표시: "Human Bones as NURBS STEP Solids, CLD Inc., CC BY-SA 4.0. Based on BodyParts3D, © The Database Center for Life Science, and OpenEar (Sieber et al., 2019)."

만든 곳: 주식회사 씨엘디 (CLD Inc.). 판마다 [Zenodo](https://zenodo.org) 에 보관되고 고유 번호(DOI)를 받습니다.
