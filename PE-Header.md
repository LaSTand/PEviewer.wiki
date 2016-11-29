## PE Header 구조의 이해
 소스 코드 분석 후 새로운 기능 추가를 위해 PE Header에 대한 보다 깊은 조사 수행

## 차례 1
PE File Format
-PE(Portable Executable)파일은 기존 UNIX에서 사용되는 COFF(Common Object File Format)을 기반으로 Microsoft에서 만든 Windows 운영체제에서 사용되는 실행 파일 형식이다.

![](https://www.google.co.kr/imgres?imgurl=http%3A%2F%2Fcfile24.uf.tistory.com%2Foriginal%2F1746EB1D49C90896954C7E&imgrefurl=http%3A%2F%2Fwww.reversecore.com%2F18&docid=nWDr2LUVv1V9-M&tbnid=zmiGgJkWbS290M%3A&vet=1&w=502&h=588&bih=696&biw=1234&ved=0ahUKEwjx9bG--83QAhUIu7wKHWFlBS4QMwgcKAEwAQ&iact=mrc&uact=8)
PE 파일의 종류 / 파일종류캡쳐사진

 
그림 / PE 기본 구조 , PE구조체 구성
![](C:\Users\SON\Desktop\ESS 실습\1.PNG)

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

Signature- PE 헤더 시작을 의미하는 ‘PE’
IMAGE_FILE_Header - 

***********************************************************************
구조체의 구성요소는 아래와 같다.
typedef struct _IMAGE_FILE_HEADER
{
     WORD Machine;
     WORD NumberOfSections;
     DWORD TimeDataStamp;
     DWORD PointerToSymbolTable;
     DWORD NumberOfSymbols;
     WORD SizeOfOptionalHeader;
     WORD Characteristics;
}
1. Machine 파일이 어느 CPU에서 실행되는지에 대한 정보를 저장

2. NumberOfSections 섹션의 개수, 0보다 커야하며 실제 개수와 다르면 실행 에러가 발생한다.
3. TimeDataStamp 파일 빌드 날짜 “요일 / 월 / 일 / 시 / 분 / 초 / 년”
4. SizeOfOptionalHeader ‘IMAGE_OPTIONAL_HEADER32’ 구조체의 크기를 나타낸다
5. Characteristics 파일에 대한 정보 포함
******************************************************************  
Characteristics define 정보  
#define IMAGE_FILE_RELOCS_STRIPPED          0x0001 // Relocation info stripped from file  
#define IMAGE_FILE_EXECUTABLE_IMAGE         0x0002 // 실행 파일  
#define IMAGE_FILE_LINE_NUMS_STRIPPED       0x0004 // line numbers tripped from file  
#define IMAGE_FILE_LOCAL_SYMS_STRIPPED      0x0008 // Local symbols stripped from file  
#define IMAGE_FILE_AGGRESIVE_VS_TRIM        0x0010 // Agressively trin working set  
#define IMAGE_FILE_LARGE_ADDRESS_AWARE      0x0020 // app can handle >2gb addresses  
#define IMAGE_FILE_BYTES_REVERSED_LO        0x0080 // bytes of machine word are reversed  
#define IMAGE_FILE_32BIT_MACHINE            0x0100 // 32bit word machine  
#define IMAGE_FILE_DEBUG_STRIPPED           0x0200 // debugging info stripped from file in. DBG file  
#define IMAGE_FILE_REMOVABLE_RUN_FROM_SWAP  0x0400 // if image is on removable media, copy and run from the swqp file  
#define IMAGE_FILE_NET_RUN_FROM_SWAP        0x0800 // if image is on net, copy and run from the swap file  
#define IMAGE_FILE_SYSTEM                   0x1000 // system file  
#define IMAGE_FILE_DLL                      0x2000 // file is a DLL  
#define IMAGE_FILE_UP_SYSTEM_ONLY           0x4000 // file should only be run on a UP machine  
#define IMAGE_FILE_BYTES_REVERSED_HI        0x8000 // bytes of machine word are reversed  
*******************************************************************  
IAT(Import Address Table)   
참조하는 DLL의 함수 위치를 담고 있는 테이블   

DLL(Dynamic Linked Library)  
라이브러리를 필요할 때마다 불러서 사용하기 위해 별도의 파일로 구성한것  
Explicit Linking : 프로그램내에서 사용되는 순간에 로딩하고 사용이 끝나면 메모리에서 해제  
Implicit Linking : 프로그램 시작할 때 같이 로딩되어 프로그램 종료 할 때 메모리에서 해제  

---------------------------------------------------------------------------------------  
IMAGE_IMPORT_DESCRIPTOR  
어떤 라이브러리를 import 하고 있는지 명시하고 있는 구조체  
그림  
    
OriginalFirstThunk : INT(Import Name Table)의 주소(RVA)  
Name : Library 이름 문자열의 주소(RVA)  
FirstThunk : IAT(Import Address Table)의 주소(RVA)  