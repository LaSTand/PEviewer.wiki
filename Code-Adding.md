[1. dll 내에서 어떤 함수를 사용하는지 보여주는 기능 추가](https://github.com/LaSTand/PEviewer/commit/53a2c8822ad6a16a6ea238c4510db33a9fb8dc42)  
   - `IMAGE_IMPORT_DESCRIPTOR`의 갯수만큼 IAT 참조  
   - `IMAGE_IMPORT_DESCRIPTOR`내의 FirstThunk 멤버를 이용 -> IAT 참조 -> 모든 함수 출력  
   -  다른 peview 도구와 비교해봤을 때 함수 몇개가 출력되지 않음.(구현 예정)

[2. 선택을 통한 section 내용 출력 기능 추가](https://github.com/LaSTand/PEviewer/tree/modified_Jseop)
  - 기존에는 모든 section을 출력을 출력
  - 수정을 통해 원하는 section만 출력하거나 전체 section 출력 가능
  - section 뿐만 아니라 다른 부분에 있어서도 원하는 부분 출력 구현 예정

[3. 구조체 기반 파일 중요 정보 출력](https://github.com/LaSTand/PEviewer/tree/SSonn)
  - NT Header 구조체 기반 정보 출력 
       (Machine / NumberOfSections / TimeDataStamp / SizeOfOptional Header / Charateristic)
  - Optional Header 구조체 기반 정보 출력
       (Magic / SizeOfCode / Entry Point / Base of code / ImageBase 등)

