`-` Image binarization, Otsu's method, local adaptive thresholding

## Preview
### Otsu's method
![image](https://user-images.githubusercontent.com/89339223/172844793-a0c78f99-ef9b-4b07-9200-d4704272a9a1.png)

### Locally adaptive thresholding
![image](https://user-images.githubusercontent.com/89339223/172844874-b33d612b-8156-4d3c-8dcf-155f75637005.png)

### Morphological operation
![image](https://user-images.githubusercontent.com/89339223/172844944-28a165b7-9b95-4366-9cb1-0f65cad5f632.png)

<br>

## 영상의 이진화(binarization)
`-` 영상의 픽셀 값을 0 또는 255(1)로 만드는 연산
- 배경(background) vs 객체 (object)
- 관심 영역 vs 비관심 영역

`-` 그레이스케일 영상의 이진화

<img src="https://user-images.githubusercontent.com/89339223/172845505-98c49fb3-b0b1-4ed1-b5f4-f361b50f7b75.png" width=400>

- T : 임계값, 문턱치, threshold
- 목적에 따라 다른 임계값이 사용되며, 임계값을 기준으로 0 또는 255(1)의 값을 매핑함

![image](https://user-images.githubusercontent.com/89339223/172845770-1b4e5acb-b6fb-415e-b374-a41427e18c8b.png)

`-` Global thresholding
- 하나의 임계값(threshold)을 이용하여 영상을 이진화 (binarization)

`-` 반복문을 이용한 영상의 이진화
```python
def thresholdUsingLoop(src, thresh, maxValue):
    # Create a output image
    dst = src.copy()
    height, width = src.shape[:2]

    # Loop over rows
    for i in range(height):
        # Loop over columns
        for j in range(width):
            if src[i, j] > thresh:
                dst[i, j] = maxValue
            else:
                dst[i, j] = 0
    return dst
```

![image](https://user-images.githubusercontent.com/89339223/172847832-d53a6d8f-c068-43a4-9893-d731e741de4e.png)

```text
Time taken = 0.633546 ...
```


`-` 벡터 연산을 이용한 영상의 이진화
```python
def thresholdUsingVectors(src, thresh, maxValue):
    # Create a black output image (all zeros)
    dst = np.zeros_like(src)
    thresholdedPixels = src > thresh

    # Assign those pixels maxValue
    dst[thresholdedPixels] = maxValue
```

![image](https://user-images.githubusercontent.com/89339223/172848224-2ac0c51e-2506-4e5c-b4db-a8a9e9516a20.png)

```text
Time taken = 0.00067329 ...
```

- 반복문을 이용한 경우보다 벡터 연산을 이용한 경우가 `훨씬 빠른 연산 시간`를 가짐

### 임계값 함수
`-` cv2.threshold(parameter)
- `src` : 입력 영상, 다채널, 8-bit 또는 32-bit 실수형
- `thresh` : 사용자 지정 임계값
- `maxval` : cv2.THRESH_BINARY 또는 cv2.THRESH_BINARY_INV 방법 사용 시 최댓값, 보통 255로 지정
- `type` : cv2.THRESH_로 시작하는 플래그, 임계값 함수 동작 지정 또는 자동 임계값 결정 방법 지정
- `retval` : 사용된 임계값
- `dst` : 출력 영상, src와 동일 크기, 동일 타입, 같은 채널 수

`-` cv2.threshold() 함수 동작 타입

![image](https://user-images.githubusercontent.com/89339223/172849667-d91fb663-1e02-4bcc-adc0-cf2ba2395845.png)

<br>

## Otsu's method
- 입력 영상이 배경(background)과 객체(object) 두 영역으로 구성되어 있다고 가정 ➡️ `bimodal histogram`
- 임계값 T에 의해 나눠지는 `두 픽셀 분포 그룹의 분산이 최소`가 되는 T 값을 선택
- 일종의 최적화 알고리즘(optimization problem)으로 이해할 수 있음

![image](https://user-images.githubusercontent.com/89339223/172852882-55856a7d-27bc-4310-8852-92273a419eb9.png)

`-` Within-class variance
- [참고1](https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=kyoungseop&logNo=140125827404)
- [참고2](https://www.quora.com/What-is-within-class-variance-between-class-and-total-class-variance-in-digital-image-processing)

![image](https://user-images.githubusercontent.com/89339223/172853749-cd754aba-f17e-416e-93d2-c8b1faff6a42.png)

![image](https://user-images.githubusercontent.com/89339223/172854075-d5d5f781-f37a-45b1-8cdd-5702da747c23.png)

- 1번 클래스의 가중치 범위 ➡️ `i=0부터 t까지`
- 2번 클래스의 가중치 범위 ➡️ `i=t+1부터 L-1까지`

`-` Otsu threshold

![image](https://user-images.githubusercontent.com/89339223/172854359-bfb74320-eae4-407d-bd42-d318dfb6b49b.png)

`-` Within-class variance의 최소화 = Between-class variance의 최대화

![image](https://user-images.githubusercontent.com/89339223/172854724-da3111df-7daf-4e7f-818b-13684eec9db5.png)

- 모든 t 값에 대하여 최적의 T를 구하므로 `처리속도가 느림`
- `점화식(recursion)`을 이용하면 모든 t에 대해서 평균을 계산하지 않아도 되므로 `처리속도가 빠름`

![image](https://user-images.githubusercontent.com/89339223/172860771-57cfccd0-f92b-4daf-9ecc-a890bfe00c8e.png)

`-` Otsu's method 적용 예시
```python
src = cv2.imread("sources/lec15/lec15_rice.png", cv2.IMREAD_GRAYSCALE)

th, dst = cv2.threshold(src, 0, 255, cv2.THRESH_BINARY | cv2.THRESH_OTSU)
print("otsu's threshold:", th)  # 131
```

![image](https://user-images.githubusercontent.com/89339223/172862014-9d26cfdb-8b37-4b61-8c44-05fba2de5cba.png)

- 영상의 아래 부분과 같이 전역 임계값(global threshold value)을 이용할 경우, 배경의 밝기에 변화가 있을 때, 이진화가 잘못되는 경우가 있음

`-` Otsu's method가 적합하지 않은 경우
- 영상의 히스토그램이 bimodal이 아닌 영상

![image](https://user-images.githubusercontent.com/89339223/172862479-40dc85bd-653d-4eee-8254-1882027dc5f9.png)

![image](https://user-images.githubusercontent.com/89339223/172862440-62eca37e-a9e2-430d-b8f9-b414ba9be9a0.png)

- 배경의 밝기가 일관되지 못한 영상

<br>

## Locally adaptive thresholding
`-` 지역 이진화의 필요성
- 사람의 눈은 관심 영역(픽셀) 주변과의 `상대적인 밝기 차이`에 민감함
- 지역 이진화(local adaptive thresholding)이란, `주변 영역의 밝기를 반영`하여 `지역마다 다른` threshold 값을 이용하는 기법을 의미함  
➡️ 균일하지 않은 조명 환경에서 촬영된 영상의 이진화에 적합

`-` 균일하지 않은 조명의 영향을 고려하기 위한 방법 1
- 불균일한 조명 성분을 보상한 뒤, 전역 이진화 수행  
➡️ Surface Fitting ➡️ Shading Compensation ➡️ Global Thresholding

![image](https://user-images.githubusercontent.com/89339223/172863295-0e5e3c44-476e-496f-8168-baf231223a06.png)

![image](https://user-images.githubusercontent.com/89339223/172863788-f2f2edb8-6c08-401d-a012-ff7f25ffb276.png)

`-` 균일하지 않은 조명의 영향을 고려하기 위한 방법 2
- 윈도우를 설정하여 영역별로 이진화를 수행

![image](https://user-images.githubusercontent.com/89339223/172864072-704e833b-46c3-44a4-81e9-f8c1b67ebb89.png)

- 윈도우 크기, 형태, overlap 정도 등의 다양한 파라미터가 있음
- 윈도우 안에 `배경 또는 객체만 존재`할 경우, `잘못된 이진화`가 될 수 있음

`-` 균일하지 않은 조명의 영향을 고려하기 위한 방법 3
- 주변 영역에서의 밝기 평균을 threshold 값에 반영
- `픽셀마다 주변 밝기를 반영한` 다른 threshold 값을 적용

![image](https://user-images.githubusercontent.com/89339223/172864552-afc54510-2868-45e4-b55d-8b34a36529d3.png)

`-` Locally adaptive thresholding 기법의 활용
- 입력 영상을 작은 영역들로 나누고, 각 영역에서 임계값(threshold value)들을 계산하여 적용

`-` cv2.adaptiveThreshold(parameter)
- `src` : 입력 영상, 그레이 스케일 영상
- `maxValue` : 임계값 함수 최댓값, 보통 255로 지정
- `adaptiveMethod` : 블록 평균 계산 방법, cv2.ADAPTIVE_THRESH_MEAN_C는 `산술 평균`, cv2.ADAPTIVE_THRESH_GAUSSIAN_C는 `가우시안 가중치 평균`을 사용
- `thresholdType` : cv2.THRESH_BINARY 또는 cv2.THRESH_BINARY_INV
- `blockSize` : 블록 크기, 3 이상의 홀수
- `C` : 블록 내 평균 값 또는 블록 내 가중 평균값에서 뺄 값, (x, y) 픽셀의 임계값으로 `T(x, y) = mu(x, y) - C`를 사용

`-` Locally adaptive thresholding 기법의 활용 예시
```python
import cv2

src = cv2.imread("sources/lec15/lec15_sudoku.jpg", cv2.IMREAD_GRAYSCALE)

def on_trackbar(pos):
    bsize = pos
    if bsize % 2 == 0:
        bsize = bsize - 1
    if bsize < 3:
        bsize = 3
    
    dst = cv2.adaptiveThreshold(src, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
                            cv2.THRESH_BINARY, bsize, 5)
    cv2.imshow("dst", dst)    

cv2.imshow("src", src)
cv2.namedWindow("dst")
cv2.createTrackbar("Block Size", "dst", 0, 200, on_trackbar)
cv2.setTrackbarPos("Block Size", "dst", 11)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

<img src="https://user-images.githubusercontent.com/89339223/172867402-d904c97d-4cf1-4bd1-b06a-866770e6533a.jpg" width=400>

<img src="https://user-images.githubusercontent.com/89339223/172867394-63d3342c-58db-4908-ad16-86eda7ec0ce0.jpg" width=400>

