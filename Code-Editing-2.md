1. * ["void *" 형식의 값을 사용하여 "SectionInfo *" 형식의 엔터티를 초기화 문제]
   * ['초기화 중': 'void *'에서 'SectionInfo *'(으)로 변환 문제]
    
     - line 110
        * (수정 전) `SectionInfo * sinfo = malloc(sizeof(SectionInfo)*NrOfSections);`
        * (수정 후) `SectionInfo * sinfo = (SectionInfo*)malloc(sizeof(SectionInfo)*NrOfSections);`

2. * ["void *" 형식의 값을 사용하여 "IMAGE_IMPORT_DESCRIPTOR *" 형식의 엔터티를 초기화 문제]
   * ['초기화 중': 'void *'에서 'IMAGE_IMPORT_DESCRIPTOR *'(으)로 변환 문제]
    
     - line 160  
        * (수정 전) `IMAGE_IMPORT_DESCRIPTOR * Imported = malloc(sizeof(IMAGE_IMPORT_DESCRIPTOR)*(count - 1));`
        * (수정 후) `IMAGE_IMPORT_DESCRIPTOR * Imported = (IMAGE_IMPORT_DESCRIPTOR *)malloc(sizeof(IMAGE_IMPORT_DESCRIPTOR)*(count - 1))`

