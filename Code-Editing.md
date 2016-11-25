 1. [VS 2015에 맞게 코드 수정](https://github.com/LaSTand/PEviewer/commit/5710d3cc9548ca762d2ed05676f9d538700150f0)
    - 28 line : `struct SectionInfo{...};`   -> typedef 선언  
                `typedef struct _SectionInfo{...} SectionInfo;`

    - 92 line : `struct SectionInfo sinfo[NrOfSections];`  -> 동적메모리 할당  
                `SectionInfo * sinfo = malloc(sizeof(SectionInfo)*NrOfSections);`

    - 146 line : `ImportDirAddr = RAW2offset(ImportsVA);`  -> 인자 수정  
                 `ImportDirAddr = RAW2offset(ImportsVA, sinfo);`

    - 157 line : `IMAGE_IMPORT_... Imported[count -1];`   -> 92 line과 동일한 문제
                 `IMAGE_IMPORT_... * Imported = malloc(sizeof(IMAGE_IMPORT...)*(count - 1));`  

 2. [Bug fix and comment adding](https://github.com/LaSTand/PEviewer/commit/62fd7a399b61405b6d7400d259052fd624446ec7)
    - 7 line : `#define LENGTHOFNAME 20`추가로 파일길이 제한
    - 60 line : `char buffer[20]` 제거 -> argv[1]을 그대로 사용
    - 67~68 line : 불필요한 코드 제거
    - + 66~72 line : input file의 길이를 체크한다. - 기존 : 널 문자오류, 현재 : BOF 방지 및 널 문자오류 제거
    - 72 line : 불필요 코드 제거 및 대체
    - 79 line : 실제 사용을 안하고 있어서, +84 line을 통해 파일 크기 출력(byte 단위)
    - 함수별 주석 추가

 3. [modify insecure code in main()](https://github.com/LaSTand/PEviewer/commit/21a9e91a19c062d27825b75c12b07ff7e515c4ac)
    - 1 line : `#define _CRT_SECURE_NO_WARNINGS` 제거
    - 76 line : ` p = fopen(argv[1], "rb");` -> `fopen_s(&p, argv[1], "rb");`

 4. [Modify an initialization error](https://github.com/LaSTand/PEviewer/commit/bf7c7e55f37510c5dc8ae777857b69c5745da3a4)
    - 110 line : malloc 수정, 형식 엔티티 초기화 수정
    - 160 line : malloc 수정, 형식 엔티티 초기화 수정
