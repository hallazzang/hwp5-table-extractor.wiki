참고: 여기서 설명하는 Hwp 파일은 Hwp5(Hwp 버전 5.0.0.0 이상) 포맷을 따르는 문서를 지칭한다.

## Hwp 파일의 기본 구조

Hwp 파일은 마이크로소프트의 [복합 이진 파일(Compound Binary File)](https://en.wikipedia.org/wiki/Compound_File_Binary_Format) 구조를 따른다.
이는 [OLE 파일](https://en.wikipedia.org/wiki/Object_Linking_and_Embedding)이라고도 불린다.
이 구조에서 Hwp 파일 하나는 하나의 디렉토리로 생각할 수 있으며, 여기에는 디렉토리(앞으로 **스토리지(Storage)** 라고 부른다)와 파일(앞으로 **스트림(Stream)** 이라고 부른다)이 포함될 수 있다.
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

이제 각 스트림에 저장되는 데이터가 무엇인지 알아보자. [[FileHeader 스트림]]에서 계속 읽을 수 있다.