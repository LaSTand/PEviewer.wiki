## Code Analysis

* 소스 코드 분석
  1. [VS 2015에 맞게 코드 수정](https://github.com/LaSTand/PEviewer/commit/5710d3cc9548ca762d2ed05676f9d538700150f0)
    - 28 line : `struct SectionInfo{...};`   -> typedef 선언  
                `typedef struct _SectionInfo{...} SectionInfo;`
                 
    - 92 line : `struct SectionInfo sinfo[NrOfSections];`  -> 구조체 배열(변수) 오류, 동적메모리 할당
                `SectionInfo * sinfo = malloc(sizeof(SectionInfo)*NrOfSections);`
    - 146 line : `ImportDirAddr = RAW2offset(ImportsVA);`  -> 인자 수정  
                 `ImportDirAddr = RAW2offset(ImportsVA, sinfo);`
    - 157 line : `IMAGE_IMPORT_... Imported[count -1];`   -> 92 line과 동일한 문제
                 `IMAGE_IMPORT_... * Imported = malloc(sizeof(IMAGE_IMPORT...)*(count - 1));`  

  2. 함수별 역할
    - `void print_section(SectionInfo *sinfo);`  
      섹션 구조체가 가지고 있는 정보를 출력해주는 역할 수행  
      출력 : Virtual Address, Virtual Size, Pointer To Raw Data, Size of Raw Data,  
            Characteristics(섹션 속성)  
    - `int RAW2offset(int input, SectionInfo * sinfo);`
      input으로 들어온 주소RVA주소 값을 File Offset으로 변경  
      IMAGE_DATA_DIRECTORY의 RVA 주소 값 -> File Offset으로 변경  
      각 섹션 별 INT(Import Nmae Table)의 RVA 주소 -> File Offset으로 변경  

  3. 구조체 
    - `SectionInfo` : 섹션 정보 출력, `print_section`이 구조체 내용출력  

  4. 프로그램 흐름  

  5. example
    - 2번, 3번 활용  
