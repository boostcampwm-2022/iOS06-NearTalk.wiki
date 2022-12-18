# 문제
- 이미지를 저장소인 Firebase Storage의 무료 버전 제공 용량은 5GB가 최대. 
- 사진 앱에서 가져오는 사진들의 용량은 MB 단위가 많아, 프로젝트 기간 중 저장소 사용량을 고려하면, 수십-수백 KB 단위로 용량 축소가 필요.

# 해결 방법
- 이미지의 크기를 최대 320x320로 제한
- 픽셀 당 비트 수(1/n) 보다는 이미지의 크기를 줄이는 것이 (1/wh ~ 1/n^2) 더 큰 효과를 보인다고 예상.
- jpeg 압축률 증가

# 결론
- jpeg 압축률을 높이는 편이 이미지 용량 감소에 큰 도움이 되었음

## UIGraphicsBeginImageContextWithOptions
func UIGraphicsBeginImageContextWithOptions(
    _ size: [CGSize](doc://com.apple.documentation/documentation/corefoundation/cgsize?language=swift),
    _ opaque: [Bool](doc://com.apple.documentation/documentation/swift/bool?language=swift),
    _ scale: [CGFloat](doc://com.apple.documentation/documentation/corefoundation/cgfloat?language=swift))
1. UIGraphicsBeginImageContextWithOptions에 들어가는 size를 320x320으로 지정

`
size = CGSize(width: size.width * percentage, height: size.height * percentage)
`

2. 현재 그래픽 Context에 이미지 그리기

`
draw(in: CGRect(origin: .zero, size: canvasSize))
`

3. Context에 있는 그림 리턴

`
return UIGraphicsGetImageFromCurrentImageContext()
`

- UIGraphicsEndImageContext()를 통해 Resize에 사용했던 Context를 지워야 한다.

### 참조
- https://developer.apple.com/documentation/uikit/1623912-uigraphicsbeginimagecontextwitho

## PHImageManager의 requestImage()의 파라미터인 targetSize 활용
func requestImage(
    for asset: [PHAsset](doc://com.apple.documentation/documentation/photokit/phasset?language=swift),
    targetSize: [CGSize](doc://com.apple.documentation/documentation/corefoundation/cgsize?language=swift),
    contentMode: [PHImageContentMode](doc://com.apple.documentation/documentation/photokit/phimagecontentmode?language=swift),
    options: [PHImageRequestOptions](doc://com.apple.documentation/documentation/photokit/phimagerequestoptions?language=swift)?,
    resultHandler: @escaping ([UIImage](doc://com.apple.documentation/documentation/uikit/uiimage?language=swift)?, [[AnyHashable](doc://com.apple.documentation/documentation/swift/anyhashable?language=swift) : Any]?) -> [Void](doc://com.apple.documentation/documentation/swift/void?language=swift)
) -> [PHImageRequestID](doc://com.apple.documentation/documentation/photokit/phimagerequestid?language=swift)

1. targetSize 설정

`
targetSize = CGSize(width: 320, height: 320)
`

- 320x320보다 크기가 큰 경우, targetSize를 320x320 -> 원본 크기로 할 경우, 시뮬레이터 기준으로 5개의 기본 사진을 사용했을 때, 메모리 사용량이 170 MB -> 470 MB로 급격하게 치솟았다.
- 320x320보다 크기가 작은 경우, resize 할 필요가 없어 원본 크기로 가져왔다.

### 번외 PHImageRequestOptions 설정
이미지 요청시 이미지 크기, 이미지 품질 등을 설정할 수 있다. 대표적인 설정값은 다음과 같다.
- deliveryMode: 이미지 품질
- resizeMode: 이미지 크기 재조정 옵션
- normalizedCropRect: Crop할 이미지의 영역 결정

### 참조 
- https://developer.apple.com/documentation/photokit/phimagemanager/1616964-requestimage
- https://developer.apple.com/documentation/photokit/phimagerequestoptions

두번째 방법인 requestImage를 통해 이미지를 가져오는 편이, Context에 이미지를 그리는 단계를 생략할 수 있어, 두번째 방법이 더 나았다.

## jpeg 압축률
UIGraphicsBeginImageContextWithOptions, PHImageRequest로 Resize한 이미지를 더 압축 시킨 방법을 찾아본 결과, UIImage.jpegData(compressionQuality:)를 통해 더 압축할 수 있었다.

<table>
<tr>
<td>PHImageRequest</td>
<td>jpegData(compressionQuality: 0.5)</td>
</tr>
<tr>
<td>113 KB</td>
<td>7 KB</td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/46563413/208293956-e5fba654-d20f-42fe-9ded-67403bac12fd.jpg" />
</td>
<td>
<img src="https://user-images.githubusercontent.com/46563413/208293963-76bd2c2a-71ab-4623-a244-5e668b4fa435.jpg" />
</td>
</tr>
</table>

- PHImageRequestOptions.deliveryMode = .fastFormat으로 저품질, 저용량으로 사진을 가져올수 있지만, 시뮬레이터 기준으로 사진을 불러오는데 에러가 발생하였다.
에러코드의 rawValue는 3303로 발생 원인은 아직 알 수 없었다.