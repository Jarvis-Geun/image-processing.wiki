`-` Image binarization, Otsu's method, local adaptive thresholding

## Preview
### Otsu's method
![image](https://user-images.githubusercontent.com/89339223/172844793-a0c78f99-ef9b-4b07-9200-d4704272a9a1.png)

### Locally adaptive thresholding
![image](https://user-images.githubusercontent.com/89339223/172844874-b33d612b-8156-4d3c-8dcf-155f75637005.png)

### Morphological operation
![image](https://user-images.githubusercontent.com/89339223/172844944-28a165b7-9b95-4366-9cb1-0f65cad5f632.png)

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
