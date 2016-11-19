## Code Analysis

  1. 함수별 역할
    - `void print_section(SectionInfo *sinfo);`  
      섹션 구조체가 가지고 있는 정보를 출력해주는 역할 수행  
      출력 : Virtual Address, Virtual Size, Pointer To Raw Data, Size of Raw Data,  
            Characteristics(섹션 속성)  

    - `int RAW2offset(int input, SectionInfo * sinfo);`
      input으로 들어온 주소RVA주소 값을 File Offset으로 변경  
      IMAGE_DATA_DIRECTORY가 가리키는 첫번째 IAT의 RVA 주소 값 -> RAW OFFSET 
      IMAGE_IMPORT_DESCRIPTOR의 INT(Import Nmae Table) 주소값 -> RAW OFFSET 

  
  2. 구조체 
    - `SectionInfo` : 섹션 정보를 담고있음, `print_section`함수가 구조체 내용출력  

  
  3. 프로그램 흐름  
    1. Command line환경에서 PEviewer로 살펴 볼 .exe파일과 함께 실행

    2. DOS HEader
      - DOS Signature 확인(e_magic - MZ), PE헤더 주소 참조(e_lfanew)

    3. NT Header
      - PE signature 확인(Signature - PE)

    4. NT Header(IMAGE_FILE_HEADER)
      - NumberOfSections를 통해 섹션 개수만큼 동적메모리 할당
      - OptionalHeader의 크기를 구해서 OptionalHeader크기만큼 파일에서 읽음

    5. NT Header(IMAGE_OPTIONAL_HEADER)
      - subsystem을 통해 (Driver File, GUI, CUI) 출력
      - EP(Entry Point) 주소 출력 - RVA, 메모리에서의 Import table 주소 출력 - RVA
      - Import Table의 크기 출력 및 ImagaeBase 출력

    6. Section Header
      - print_section함수를 이용해서 각 섹션별 정보 출력

    7. IAT(Import Address Table)
      - RAW2offset 함수를 이용해 IMAGE_DATA_DIRECTORY내 IMPORT Table 주소를 RAW OFFSET주소로 변경
      - IMAGE_IMPORT_DESCRIPTOR가 몇개 존재하는지 구함(count변수 -1)만큼의 Import DLL이 존재한다는 것임.
      - RAW2offset 함수를 이용해 각각의 IMAGE_IMPORT_DESCRIPTOR내의 INT 값을 RAW OFFSET으로 변경
      - 구해진 RAW OFFSET주소를 참조해 Import하는 DLL 이름을 출력


  4. example
    - 2번, 3번 활용  
