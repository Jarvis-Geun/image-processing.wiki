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

![image](https://user-images.githubusercontent.com/89339223/172845505-98c49fb3-b0b1-4ed1-b5f4-f361b50f7b75.png)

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

