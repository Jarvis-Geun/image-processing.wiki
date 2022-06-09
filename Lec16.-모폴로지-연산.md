`-` Erosion, dilation, opening, closing

# 모폴로지 연산
`-` 모폴로지(Morphology) 연산이란?
- 영상을 형태학적인 측면에서 다루는 기법
- 밝기정보가 아닌, 이진 영역(blob) 형태에 대한 정보를 중심적으로 다루는 기법
- 다양한 영상 처리 시스템에서 전처리(pre-processing) 또는 후처리(post-processing) 과정에서 많이 사용

`-` 구조 요소(Structuring element)
- 모폴로지 연산은 구조 요소(structuring element)를 기반으로 연산이 수행됨
- 모폴로지 연산의 결과를 결정하는 커널, 마스크, 윈도우

![image](https://user-images.githubusercontent.com/89339223/172874229-2a72c208-8a53-43db-bfee-ad9fc6fa1dbb.png)

<br>

## 모폴로지 연산 : 침식과 팽창
### 이진 영상의 침식(erosion) 연산
- 구조 요소가 객체 영역(255) 내부에 `완전히 포함될 경우에만` 고정점(anchor) 픽셀을 255로 설정
- 침식 연산은 `객체 외각을 0으로 만드는 연산`을 수행함 ➡️ 객체의 영역이 감소함

![image](https://user-images.githubusercontent.com/89339223/172874722-fa31a1f1-c18d-4599-aec1-67b0d65656d6.png)

### 이진 영상의 팽창(dilation) 연산
- 구조 요소와 객체 영역(255)이 한 픽셀이라도 만날 경우, 고정점(anchor) 픽셀을 255로 설정
- 침식 연산은 객체 외각을 확대시키는 연산을 수행함 ➡️ 객체의 영역이 확대됨

### 침식과 팽창 함수
`-` cv2.erode(parameter) & cv2.dilate(parameter)
- `src` : 입력 영상
- `kernel` : 구조 요소, `getStructuringElement()` 함수에 의해 생성 가능, None을 지정할 경우 3x3 사각형 구조 요소 사용
- `dst` : 출력 영상, src와 동일 크기, 동일 타입
- `anchor` : 고정점 위치, 기본값 (-1, -1)을 사용하면 중앙점을 사용
- `iterations` : 반복 횟수, 기본값은 1
- `borderType` : 가장자리 픽셀 확장 방식, 기본값은 cv2.BORDER_CONSTANT
- `borderValue` : cv2.BORDER_CONSTANT인 경우, 확장된 가장자리 픽셀을 채울 값

### 모폴로지 구조 요소 생성
`-` cv2.getStructuringElement(parameter)
- `shape` : 구조 요소 모양을 나타내는 플래그  
cv2.MORPH_RECT ➡️ 사각형 모양  
cv2.MORPH_CROSS ➡️ 십자가 모양  
cv2.MORPH_ELLIPSE ➡️ 사각형에 내접하는 타원
- `ksize` : 구조 요소 크기, (width, height) 튜플
- `anchor` : MORPH_CROSS 모양의 구조 요소에서 고정점 좌표, (-1, -1)을 지정하면 중앙점을 사용
- `retval` : 0과 1로 구성된 cv2.CV_8UC1 타입의 행렬, numpy ndarray

### 이진 영상의 침식과 팽창 예시
```python
import cv2

src = cv2.imread("sources/lec16/lec16_circuit.bmp", cv2.IMREAD_GRAYSCALE)

# se : structuringe element
se = cv2.getStructuringElement(cv2.MORPH_RECT, (5, 3))
dst1 = cv2.erode(src, se)
dst2 = cv2.dilate(src, None)

cv2.imshow("src", src)
cv2.imshow("erosion", dst1)
cv2.imshow("dilation", dst2)

cv2.imwrite("results/lec16/circuit_src.jpg", src)
cv2.imwrite("results/lec16/circuit_erosion.jpg", dst1)
cv2.imwrite("results/lec16/circuit_dilation.jpg", dst2)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

![image](https://user-images.githubusercontent.com/89339223/172878935-95d7ea0c-d1ed-4e82-958e-fd834b009589.png)

<br>

## 모폴로지 연산 : 열기와 닫기
### 침식과 팽창 연산의 특징
- 침식과 팽창은 연산을 반복함에 따라 객체 영역(255)의 넓이가 작아지거나 커지게 됨

### 열기(Opening) 연산
- 작은 객체(noise)가 사라지고 얇은 연결선이 끊어짐

`-` 열기(opening) = 침식(erosion) ➡️ 팽창(dilation)

### 닫기 (Closing) 연산
- 작은 홀(hall)이 사라짐

`-` 닫기(closing) = 팽창(dilation) ➡️ 침식(erosion)

<img src="https://user-images.githubusercontent.com/89339223/172879651-40efcc5e-bb76-4183-9314-5abfbc383263.png" width=400>

### 범용 모폴로지 연산 함수

`-` cv2.morpholopyEx(parameter)
- `src` : 입력 영상
- `op` : 모폴로지 연산 플래그  
cv2.MORPH_ERODE ➡️ 침식  
cv2.MORPH_DILATE ➡️ 팽창  
cv2.MORPH_OPEN ➡️ 열기  
cv2.MORPH_CLOSE ➡️ 닫기  
cv2.MORPH_GRADIENT ➡️ 모폴로지 그래디언트 = 팽창 - 침식
- `kernel` : 구조 요소
- `dst` : 출력 영상, src와 동일 크기, 동일 타입

![image](https://user-images.githubusercontent.com/89339223/172881125-3de21a8b-a9f0-4b06-ab24-ac10988a23cc.png)

