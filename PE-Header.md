## PE Header 구조의 이해
 소스 코드 분석 후 새로운 기능 추가를 위해 PE Header에 대한 보다 깊은 조사 수행

## 차례 1
PE File Format
-PE(Portable Executable)파일은 기존 UNIX에서 사용되는 COFF(Common Object File Format)을 기반으로 Microsoft에서 만든 Windows 운영체제에서 사용되는 실행 파일 형식이다.


PE 파일의 종류 / 파일종류캡쳐사진
 
그림 / PE 기본 구조 , PE구조체 구성

-PE 헤더는 DOS Header + DOS Stub + NT Header(File Header + Optional Header) + Section Headers를 포함하고 있으며, PE 바디는 여러 섹션(Section)을 포함하고 있다. 




PE 상세 구조

1. DOS Header 
PE 구조체를 살펴보면, 처음 위치에 0x4D 0x5A라는 값을 확인할 수 있다. 
이 값을 매직(Magic)이라고 하며, 아스키(ASCII) 값으로 MZ라고 표현된다. 
   e_magic : DOS Signature (4D5A :  “MZ”)
또한 주목해야할 부분인 e_lfanew 값은 다음 구조체인 NT 헤더(Header)가 시작되는 위치를 가리키는 Offset을 표시한다.
   e_lfanew : NT Header Offset 표시



2. DOS Stub
DOS 스터브(Stub)는 DOS에서 사용하는 코드를 담고 있다. 이 데이터는 존재 자체도 옵션으로 부여되고 사이즈 또한 일정하지 않다. 게다가 해당 데이터가 PE에서 확인되지 않아도 동작에는 전혀 지장이 없다. “This program cannot be run in DOS Mode”



3. NT Header
DOS Stub 부분을 지나면 아스키 값으로 ‘PE’라고 표시된 글씨를 확인할 수 있다. 이 지점부터가 NT 헤더(Header)라고 볼 수 있는데, PE는 헥스(Hex) 값으로 0x50 0x45 0x00 0x00라는 값으로 표현된다. NT 헤더의 크기는 0xF8이며, 해당 데이터의 크기는 파일 헤더(File Header)와 옵셔널 헤더(Optional Header)를 포함한 크기이다. 즉, 이 데이터의 크기는 NT 헤더 시그니처(PE) + 파일 헤더 + 옵셔널 헤더인 것이다.
 
