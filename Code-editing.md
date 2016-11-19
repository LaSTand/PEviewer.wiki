1. [VS 2015에 맞게 코드 수정](https://github.com/LaSTand/PEviewer/commit/5710d3cc9548ca762d2ed05676f9d538700150f0)
    - 28 line : `struct SectionInfo{...};`   -> typedef 선언  
                `typedef struct _SectionInfo{...} SectionInfo;`
                 
    - 92 line : `struct SectionInfo sinfo[NrOfSections];`  -> 구조체 배열(변수) 오류, 동적메모리 할당
                `SectionInfo * sinfo = malloc(sizeof(SectionInfo)*NrOfSections);`

    - 146 line : `ImportDirAddr = RAW2offset(ImportsVA);`  -> 인자 수정  
                 `ImportDirAddr = RAW2offset(ImportsVA, sinfo);`

    - 157 line : `IMAGE_IMPORT_... Imported[count -1];`   -> 92 line과 동일한 문제
                 `IMAGE_IMPORT_... * Imported = malloc(sizeof(IMAGE_IMPORT...)*(count - 1));`  

2. [Bug fix and comment adding](https://github.com/LaSTand/PEviewer/commit/62fd7a399b61405b6d7400d259052fd624446ec7)



