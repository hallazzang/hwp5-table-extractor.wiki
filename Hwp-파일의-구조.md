참고: 여기서 설명하는 Hwp 파일은 Hwp5(Hwp 버전 5.0.0.0 이상) 포맷을 따르는 문서를 지칭한다.

## Hwp 파일의 기본 구조

Hwp 파일은 마이크로소프트의 [복합 파일(Compound File)](https://ko.wikipedia.org/wiki/복합_파일_이진_형식) 구조를 따른다.
따라서 Hwp 파일 하나를 디렉토리로 생각할 수 있으며, 여기에는 디렉토리(앞으로 **스토리지(Storage)** 라고 부른다)와 파일(앞으로 **스트림(Stream)** 이라고 부른다)이 포함되어 있다.
이를 다이어그램으로 나타내면 다음과 같다(공식 문서에서 예시를 든 구조를 그대로 옮겨왔다).

```
Hwp File/
├───FileHeader
├───DocInfo
├───BodyText/
│   ├───Section0
│   ├───Section1
│   └───...
├───\005HwpSummaryInformation
├───BinData/
│   ├───BinaryData0
│   ├─── BinaryData1
│   └─── ...
├───PrvText
├───PrvImage
├───DocOptions/
│   ├───_LinkDoc
│   ├───DrmLicense
│   └───...
│   Scripts/
│   ├───DefaultJScript
│   ├───JScriptVersion
│   └───...
│   XMLTemplate/
│   ├───Schema
│   ├───Instance
│   └───...
└───DocHistory/
    ├───VersionLog0
    ├───VersionLog1
    └───...
```

이름 끝에 슬래쉬(/)를 붙여 놓은 노드들은 스토리지고, 그렇지 않은 노드들은 스트림이다.

작업을 시작하기 전에 과연 진짜 Hwp 파일이 이렇게 이루어져 있는지 확인할 수 있다면 좋을 것이다.
이 위키에서는 한글 문서를 파싱하고자 하는 다른 개발자들을 위해 본문에서 설명하는 것들을 하나씩 확인해볼 수 있도록 예제 코드를 제공한다.
글이 작성된 시점을 기준으로 파이썬 3.6.1이 최신이고, 위키에서는 이를 이용하여 설명을 하니 참고하도록 한다.

### 예제 코드

실행을 위해서 `olefile` 모듈이 설치되어 있어야 한다. `pip install olefile`로 설치하자.

```python
import olefile

ole = olefile.OleFileIO('test.hwp')
print(ole.listdir())
```

`test.hwp` 파일이 뭐냐에 따라 다르겠지만 결과는 아마 다음과 비슷할 것이다:

```python
[['\x05HwpSummaryInformation'], ['BodyText', 'Section0'],
 ['DocInfo'], ['DocOptions', '_LinkDoc'], ['FileHeader'],
 ['PrvImage'], ['PrvText'], ['Scripts', 'DefaultJScript'],
 ['Scripts', 'JScriptVersion']]
```

어떤 이유에서인지 모르겠지만 `olefile` 모듈에서는 경로를 슬래쉬(/)로 나눈 리스트로 표현한다.
즉, 이를 우리에게 익숙한 파일 경로로 변환하면(`'/'.join(paths)` 등을 이용하여) 다음과 같다:

```python
['\x05HwpSummaryInformation', 'BodyText/Section0',
 'DocInfo', 'DocOptions/_LinkDoc', 'FileHeader',
 'PrvImage', 'PrvText', 'Scripts/DefaultJScript',
 'Scripts/JScriptVersion']
```

이는 위에서 설명한 구조와 같음을 확인할 수 있다. 여기에 보이는 모든 경로는 스트림을 가리킨다.
이왕 파일을 연 김에 각 스트림에서 데이터도 읽어 보자.
`olefile`에서 스트림을 열 때는 `OleFileIO.openstream`에 스트림의 경로를 넘겨주면 된다.
이 때, 스트림의 경로는 `['BodyText', 'Section0']`의 형태와 `'BodyText/Section0'`의 형태 모두 허용됨을 알아두자.

```python
stream = ole.openstream('FileHeader')
data = stream.read()
print(data[:32])
# b'HWP Document File\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00'
```

완벽하다.

## 각 부분에 대한 설명

### FileHeader 스트림

FileHeader 스트림에는 Hwp 파일에 대한 정보가 들어간다.

|자료형|길이(바이트)|설명|
|:-:|:-:|:--|
|`BYTE[32]`|4|시그니쳐. 문서 파일은 "HWP Document File"
|`UINT32`|4|버전. 0xMMnnPPrr의 형태. 예) 0x05000205 -> 5.0.2.5|
|`UINT32`|4|속성(아래에서 추가 설명)|
|`BYTE[216]`|216|예약|

앞으로는 데이터의 구조를 위와 같은 표로 나타낼 것이다.
`BYTE`, `UINT32` 등의 자료형은 잘 알고 있을 것이라 믿고 따로 설명하지 않는다.
요소가 여러 번 반복되는 경우에는 `자료형[반복횟수]`와 같은 식으로 표현한다.

시그니쳐는 이 문서가 Hwp 문서라는 것을 확인하는 용도이니 넘어가고, 파싱을 하고자할 때는 버전을 잘 알고 있어야 한다.
이후에 설명할 각각의 레코드들에서 버전에 따라 존재하는 필드가 있고 존재하지 않는 필드가 있기 때문이다.
속성에는 문서의 속성이 들어가는데, 각 비트 범위에 대한 자세한 설명은 다음과 같다.

|비트 범위|설명|
|:--|:--|
|0|압축 여부|
|1|암호 설정 여부|
|2|배포용 문서 여부|
|3|스크립트 저장 여부|
|4|DRM 보안 문서 여부|
|5|XMLTemplate 스토리지 존재 여부|
|6|문서 이력 관리 존재 여부|
|7|전자 서명 정보 존재 여부|
|8|공인 인증서 암호화 여부|
|9|전자 서명 예비 저장 여부|
|10|공인 인증서 DRM 보안 문서 여부|
|11|CCL 문서 여부|
|12~31|예약|

이 중에서 특히 중요한 것은 '압축 여부'와 '암호 설정 여부', '배포용 문서 여부'이다.
대부분의 Hwp 파일들은 zlib를 이용하여 압축되어 있다.
그러나 그렇지 않은 경우가 있을 수도 있으니 이 플래그를 반드시 확인해야 한다.
또한 문서가 암호화 되어 있을 수 있기 때문에 암호 설정 여부도 알아야 한다.
그리고 배포용 문서가 아닌 문서는 `'BodyText/SectionN'` 스트림에 본문 데이터가 저장되는 반면
배포용 문서에는 `'ViewText/SectionN'` 스트림에 본문 데이터가 저장되니 기억해두자.