## Code Analysis

* 소스 코드 분석
  1. [VS 2015에 맞게 코드 수정](https://github.com/LaSTand/PEviewer/commit/5710d3cc9548ca762d2ed05676f9d538700150f0)
    - 28 line : `struct SectionInfo{...};`   -> `typedef struct _SectionInfo{...} SectionInfo;`

  2. 각 함수별 역할
    - VA, Virtualsize, SizeofRaw, Ptr2Raw, Characteristics 기능별 체크
  3. 프로그램 흐름
  4. example
    - 2번, 3번 활용
