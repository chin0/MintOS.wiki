실행 가능한 C 코드 커널 생성 방법

- 지금까지는 각 파트의 소스파일은 단일 파일로 구성되어있었고, 각 파일은 NASM 컴파일러를 통해 바이너리 파일 형태로 생성되었음.
- 현재 보호 모드 커널 역시 엔트리 포인트 소스 파일 하나로 구성되어 있으며, 512바이트로 정렬되어 OS이미지 파일에 결합되는 구조를 하고 있음.
- 이 챕터에서는 C 소스 파일을 추가하고, 이를 빌드하여 보호 모드 커널 이미지에 통합하는것임.
  - C언어로 작성한 커널을 보호 모드 엔트리 포인트의 뒷부분에 연결
  - 엔트리포인트에서는 C 커널의 시작부분으로 이동
- C코드는 어셈블리어 코드와 달리 컴파일과 링크 과정을 거쳐서 최종 결과물이 생성됨.
  - 컴파일 과정은 소스 파일을 중간단계인 Object File로 변환하는 과정
    - 소스파일을 해석하여 코드 영역과 데이터 영역으로 나누고, 이러한 메모리 영역에 대한 정보를 생성하는 단계
  - 링크
    - 오브젝트 파일의 정보를 취합하여 실행파일에 통합하며, 필요한 라이브러리 등을 연결해주는 역할을 하는 단계임.



빌드 조건과 제약사항

- 엔트리 포인트가 C 코드를 실행하려면 적어도 아래의 3가지 제약 조건은 만족해야함.
  1. C 라이브러리를 사용하지 않게 빌드해야함.
     - 커널은 자신을 실행하기 위한 최소한의 환경만 설정하기때문에 라이브러리 함수가 정상적으로 실행되지않음.
     - 그리고 보호모드 커널이 실행되면 C 라이브러리가 없으므로 실행안됨.
  2. 0x10200 위치에서 실행하게끔 빌드.
     - 0x10000의 위치에는 6장에서 작성한 섹터 크기의 보호모드 엔트리가 있으므로 512바이트 이후인 0x10200에 C 코드중 가장 먼저 실행될 함수가 있어야함.
     - 커널이 실행되는 어드레스가 중요한 이유는 선형 주소를 참조하게 생성하는 코드나 데이터 때문임
       - C언어에서 전역변수의 어드레스나 함수의 어드레스를 참조하는 경우 실제로 존재하는 선형 주소로 변환됨.
       - 따라서 메모리에 로딩되는 어드레스가 변한다면, 이러한 값들 역시 변경해줘야 정상적으로 동작됨.
  3. 코드나 데이터 외에 기타 정보를 포함하지 않은 순수한 바이너리 파일이여야함.
     - ELF, PE같은 포맷이 아닌, 순수한 코드여야함.

라이브러리를 사용하지 않는 오브젝트 파일 생성

    x86-pc-linux-gcc -m32 -ffreestanding Main.c

- -c : 소스 파일을 오브젝트로 변환하는 컴파일 단계까지만 처리
- -ffreestanding: 라이브러리를 사용하지 않음
- 둘이 조합하면 라이브러리를 사용하지 않는 오브젝트 파일을 생성할수있음.

오브젝트 파일 링크 - 라이브러리를 사용하지 않고 특정 어드레스에서 실행 가능한 커널 이미지 파일 생성 방법

- 실행 파일을 구성하는 섹션의 배치와 로딩될 어드레스, 코드 내에서 가장 먼저 실행될 코드인 엔트리 포인트를 지정해줘야함
- 섹션배치를 다시 하는 이유는 실행파일이 링크될때 코드나 데이터 이외에 디버깅 관련 정보와 심볼 정보등이 포함되기 때문.
- 이러한 정보들은 커널을 실행하는데 직접적인 관련이 없으므로, 최종 바이너리 파일을 생성할 때 이를 제거하려고 섹션을 재배치하는것임.
- 섹션을 재배치하여 코드와 데이터를 실행 파일 앞쪽으로 이동시키면 손쉽게 나머지 부분을 제거할수있음.

섹션

- 실행 파일 또는 오브젝트 파일에 있으며 공통된 속성(코드,데이터, 각종 심볼과 디버깅 정보)등을 담는 영역
- 소스코드를 컴파일하여 생성한 오브젝트 파일은 각 섹션의 크기와 파일 내에 있는 오프셋 정보만 들어있음.
  - 왜냐하면, 오브젝트 파일은 중간 단계의 생성물로, 다른 오브젝트 파일과 합쳐지기 때문에 합쳐지는 순서에 따라서 섹션의 어드레스는 얼마든지 달라질수있기 때문임.
- 실행 파일이나 오브젝트 파일에는 무수히 많은 섹션이 존재하지만, 핵심 역할을 하는 섹션은 다음 세가지가 있음.
  - .text
    - 함수의 실제 코드가 저장되는 영역
    - Read-only
  - .data
    - 초기화된 전역 변수 혹은 0이 아닌 값으로 초기화된 정적 변수등이 저장되는 영역
    - 데이터를 저장하는 섹션이므로 읽기/쓰기 속성을 가짐.
  - .bss
    - .data에 포함되는 데이터와 거의 같으나 초기화되지 않은 변수만 포함된다는것이 차이점.
    - .bss섹션은 0으로 초기화될 뿐, 실제 데이터가 없으므로 실행 파일이나 오브젝트 파일 상에는 별도의 영역을 차지하지 않음. 하지만, 메모리에 로딩되었을때 코드는 해당 영역 변수들의 초깃값이 0이라고 가정함. 따라서 정상적으로 프로그램을 실행하려면 메모리에 로딩할 때, .bss 영역을 모두 0으로 초기화해야함.



- 오브젝트 파일을 결합하여 정리하고 실제 메모리에 로딩될 위치를 결정하는것이 바로 링커이며 이러한 과정을 링크 또는 링킹이라고 함.
  - 링커는 오브젝트 파일을 모아 섹션을 통합하고 그에 따라 어드레스를 조정하며, 외부 라이브러리에 있는 함수를 연결해주는것임.
  - 링커가 실행파일을 만들려면 파일 구성에 대한 정보가 필요함. 이때 사용하는것이 링커스크립트임.
- 링커 스크립트
  - 각 섹션의 배치 순서와 시작 어드레스, 섹션 크기 정렬등의 정보를 저장해 놓은 텍스트형태의 파일

    /* Default linker script, for normal executables */
    OUTPUT_FORMAT("elf32-i386", "elf32-i386",
    	      "elf32-i386")
    OUTPUT_ARCH(i386)
    ENTRY(_start)
    SEARCH_DIR("/opt/cross/i386-pc-linux/lib32"); SEARCH_DIR("/opt/cross/i386-pc-linux/lib");
    SECTIONS
    {
      /* Read-only sections, merged into text segment: */
      PROVIDE (__executable_start = SEGMENT_START("text-segment", 0x08048000)); . = SEGMENT_START("text-segment", 0x08048000) + SIZEOF_HEADERS;
      .interp         : { *(.interp) }
      .note.gnu.build-id : { *(.note.gnu.build-id) }
      .hash           : { *(.hash) }
      .gnu.hash       : { *(.gnu.hash) }
      .dynsym         : { *(.dynsym) }
      .dynstr         : { *(.dynstr) }
      .gnu.version    : { *(.gnu.version) }
      .gnu.version_d  : { *(.gnu.version_d) }
      .gnu.version_r  : { *(.gnu.version_r) }
      .rel.init       : { *(.rel.init) }
      .rel.text       : { *(.rel.text .rel.text.* .rel.gnu.linkonce.t.*) }
      .rel.fini       : { *(.rel.fini) }
      .rel.rodata     : { *(.rel.rodata .rel.rodata.* .rel.gnu.linkonce.r.*) }
      .rel.data.rel.ro   : { *(.rel.data.rel.ro .rel.data.rel.ro.* .rel.gnu.linkonce.d.rel.ro.*) }
      .rel.data       : { *(.rel.data .rel.data.* .rel.gnu.linkonce.d.*) }
      .rel.tdata	  : { *(.rel.tdata .rel.tdata.* .rel.gnu.linkonce.td.*) }
      .rel.tbss	  : { *(.rel.tbss .rel.tbss.* .rel.gnu.linkonce.tb.*) }
      .rel.ctors      : { *(.rel.ctors) }
      .rel.dtors      : { *(.rel.dtors) }
      .rel.got        : { *(.rel.got) }
      .rel.bss        : { *(.rel.bss .rel.bss.* .rel.gnu.linkonce.b.*) }
      .rel.ifunc      : { *(.rel.ifunc) }
      .rel.plt        :
        {
          *(.rel.plt)
          PROVIDE_HIDDEN (__rel_iplt_start = .);
          *(.rel.iplt)
          PROVIDE_HIDDEN (__rel_iplt_end = .);
        }
      .init           :
      {
        KEEP (*(SORT_NONE(.init)))
      }
      .plt            : { *(.plt) *(.iplt) }
      .text           :
      {
        *(.text.unlikely .text.*_unlikely .text.unlikely.*)
        *(.text.exit .text.exit.*)
        *(.text.startup .text.startup.*)
        *(.text.hot .text.hot.*)
        *(.text .stub .text.* .gnu.linkonce.t.*)
        /* .gnu.warning sections are handled specially by elf32.em.  */
        *(.gnu.warning)
      }
      .fini           :
      {
        KEEP (*(SORT_NONE(.fini)))
      }
      PROVIDE (__etext = .);
      PROVIDE (_etext = .);
      PROVIDE (etext = .);
      .rodata         : { *(.rodata .rodata.* .gnu.linkonce.r.*) }
      .rodata1        : { *(.rodata1) }
      .eh_frame_hdr : { *(.eh_frame_hdr) }
      .eh_frame       : ONLY_IF_RO { KEEP (*(.eh_frame)) }
      .gcc_except_table   : ONLY_IF_RO { *(.gcc_except_table
      .gcc_except_table.*) }
      /* These sections are generated by the Sun/Oracle C++ compiler.  */
      .exception_ranges   : ONLY_IF_RO { *(.exception_ranges
      .exception_ranges*) }
      /* Adjust the address for the data segment.  We want to adjust up to
         the same address within the page on the next page up.  */
      . = ALIGN (CONSTANT (MAXPAGESIZE)) - ((CONSTANT (MAXPAGESIZE) - .) & (CONSTANT (MAXPAGESIZE) - 1)); . = DATA_SEGMENT_ALIGN (CONSTANT (MAXPAGESIZE), CONSTANT (COMMONPAGESIZE));
      /* Exception handling  */
      .eh_frame       : ONLY_IF_RW { KEEP (*(.eh_frame)) }
      .gcc_except_table   : ONLY_IF_RW { *(.gcc_except_table .gcc_except_table.*) }
      .exception_ranges   : ONLY_IF_RW { *(.exception_ranges .exception_ranges*) }
      /* Thread Local Storage sections  */
      .tdata	  : { *(.tdata .tdata.* .gnu.linkonce.td.*) }
      .tbss		  : { *(.tbss .tbss.* .gnu.linkonce.tb.*) *(.tcommon) }
      .preinit_array     :
      {
        PROVIDE_HIDDEN (__preinit_array_start = .);
        KEEP (*(.preinit_array))
        PROVIDE_HIDDEN (__preinit_array_end = .);
      }
      .init_array     :
      {
        PROVIDE_HIDDEN (__init_array_start = .);
        KEEP (*(SORT(.init_array.*)))
        KEEP (*(.init_array ))
        PROVIDE_HIDDEN (__init_array_end = .);
      }
      .fini_array     :
      {
        PROVIDE_HIDDEN (__fini_array_start = .);
        KEEP (*(SORT(.fini_array.*)))
        KEEP (*(.fini_array ))
        PROVIDE_HIDDEN (__fini_array_end = .);
      }
      .ctors          :
      {
        /* gcc uses crtbegin.o to find the start of
           the constructors, so we make sure it is
           first.  Because this is a wildcard, it
           doesn't matter if the user does not
           actually link against crtbegin.o; the
           linker won't look for a file to match a
           wildcard.  The wildcard also means that it
           doesn't matter which directory crtbegin.o
           is in.  */
        KEEP (*crtbegin.o(.ctors))
        KEEP (*crtbegin?.o(.ctors))
        /* We don't want to include the .ctor section from
           the crtend.o file until after the sorted ctors.
           The .ctor section from the crtend file contains the
           end of ctors marker and it must be last */
        KEEP (*(EXCLUDE_FILE (*crtend.o *crtend?.o ) .ctors))
        KEEP (*(SORT(.ctors.*)))
        KEEP (*(.ctors))
      }
      .dtors          :
      {
        KEEP (*crtbegin.o(.dtors))
        KEEP (*crtbegin?.o(.dtors))
        KEEP (*(EXCLUDE_FILE (*crtend.o *crtend?.o ) .dtors))
        KEEP (*(SORT(.dtors.*)))
        KEEP (*(.dtors))
      }
      .jcr            : { KEEP (*(.jcr)) }
      .data.rel.ro : { *(.data.rel.ro.local* .gnu.linkonce.d.rel.ro.local.*) *(.data.rel.ro .data.rel.ro.* .gnu.linkonce.d.rel.ro.*) }
      .dynamic        : { *(.dynamic) }
      .got            : { *(.got) *(.igot) }
      . = DATA_SEGMENT_RELRO_END (SIZEOF (.got.plt) >= 12 ? 12 : 0, .);
      .got.plt        : { *(.got.plt)  *(.igot.plt) }
      .data           :
      {
        *(.data .data.* .gnu.linkonce.d.*)
        SORT(CONSTRUCTORS)
      }
      .data1          : { *(.data1) }
      _edata = .; PROVIDE (edata = .);
      . = .;
      __bss_start = .;
      .bss            :
      {
       *(.dynbss)
       *(.bss .bss.* .gnu.linkonce.b.*)
       *(COMMON)
       /* Align here to ensure that the .bss section occupies space up to
          _end.  Align after .bss to ensure correct alignment even if the
          .bss section disappears because there are no input sections.
          FIXME: Why do we need it? When there is no .bss section, we don't
          pad the .data section.  */
       . = ALIGN(. != 0 ? 32 / 8 : 1);
      }
      . = ALIGN(32 / 8);
      . = SEGMENT_START("ldata-segment", .);
      . = ALIGN(32 / 8);
      _end = .; PROVIDE (end = .);
      . = DATA_SEGMENT_END (.);
      /* Stabs debugging sections.  */
      .stab          0 : { *(.stab) }
      .stabstr       0 : { *(.stabstr) }
      .stab.excl     0 : { *(.stab.excl) }
      .stab.exclstr  0 : { *(.stab.exclstr) }
      .stab.index    0 : { *(.stab.index) }
      .stab.indexstr 0 : { *(.stab.indexstr) }
      .comment       0 : { *(.comment) }
      /* DWARF debug sections.
         Symbols in the DWARF debugging sections are relative to the beginning
         of the section so we begin them at 0.  */
      /* DWARF 1 */
      .debug          0 : { *(.debug) }
      .line           0 : { *(.line) }
      /* GNU DWARF 1 extensions */
      .debug_srcinfo  0 : { *(.debug_srcinfo) }
      .debug_sfnames  0 : { *(.debug_sfnames) }
      /* DWARF 1.1 and DWARF 2 */
      .debug_aranges  0 : { *(.debug_aranges) }
      .debug_pubnames 0 : { *(.debug_pubnames) }
      /* DWARF 2 */
      .debug_info     0 : { *(.debug_info .gnu.linkonce.wi.*) }
      .debug_abbrev   0 : { *(.debug_abbrev) }
      .debug_line     0 : { *(.debug_line .debug_line.* .debug_line_end ) }
      .debug_frame    0 : { *(.debug_frame) }
      .debug_str      0 : { *(.debug_str) }
      .debug_loc      0 : { *(.debug_loc) }
      .debug_macinfo  0 : { *(.debug_macinfo) }
      /* SGI/MIPS DWARF 2 extensions */
      .debug_weaknames 0 : { *(.debug_weaknames) }
      .debug_funcnames 0 : { *(.debug_funcnames) }
      .debug_typenames 0 : { *(.debug_typenames) }
      .debug_varnames  0 : { *(.debug_varnames) }
      /* DWARF 3 */
      .debug_pubtypes 0 : { *(.debug_pubtypes) }
      .debug_ranges   0 : { *(.debug_ranges) }
      /* DWARF Extension.  */
      .debug_macro    0 : { *(.debug_macro) }
      .gnu.attributes 0 : { KEEP (*(.gnu.attributes)) }
      /DISCARD/ : { *(.note.GNU-stack) *(.gnu_debuglink) *(.gnu.lto_*) }
    }

- 위 링커스크립트는 크로스컴파일러의 elf_i386.x 스크립트임.
  - 링커스크립트의 사용법은 Binutils의 ld관련 웹페이지를 참고.
  - 위 스크립트에서 섹션배치와 섹션 크기 정렬에 대한 내용만 수정하면 됨.
  - 링커스크립트를 잘 보면 아래와 같은 형태가 반복됨을 볼수있음.
      SECTIONS
      {
        	SectionName Load Address : ; 섹션 이름과 메모리에 로드할 어드레스
        	{
            *(.text) ; 오브젝트 파일의 섹션중에 SectionNane에 통합할 섹션이름
            --- 생략 ---
            . = ALIGN(AlignValue) ; .: 현재 어드레스
            						;ALIGN(value) 현재 위치를 value의 값으로 정렬한 어드레스
            						;현재 어드레스를 AlignValue에 맞추어 이동, 다음 섹션의 시작은 AlignValue의 배수
        	} = 0x00000000 ;섹션을 채울 기본 값
        	--- 생략 ---
      }
  - 섹션의 재배치는 텍스트나 데이터와 관계된 섹션(.tdata, .tbss 등등..)을 가장 앞으로 이동함으로써 처리할수있음.
  - 정렬부분 ALIGN()부분의 값을 수정함으로써 변경. 우리는 편의상 섹터크기(512바이트)로 맞춤.
    - 이후 커널의 공간이 부족하다면 이 값을 더 작게 줄임으로써 보호 모드 커널이 차지하는 비중을 줄일수있음.

- 링커스크립트를 이용해서 라이브러리를 사용하지 않고 실행 파일을 생성하는 명령어는 다음과 같다.
      x86-64-pc-linux-ld -melf_i386 -T elf_i386.x -nostdlib Main.o -o Main.elf
  - -melf_i386 : 2장에서 크로스 컴파일한 Binutils가 기본적으로 64비트 코드를 생성하므로 32비트 실행 파일을 위해 설정한 옵션
  - -T : 링커스크립트 지정
  - -nostdlib: 표준라이브러리를 사용하지 않고 링크 수행

로딩할 메모리 어드레스와 엔트리 포인트 지정

- 어셈블리어로 작성된 부트로더나 보호 모드 엔트리 포인트처럼 C 코드 역시 로딩될 메모리를 미리 예측하고 그에 맞춰 이미지를 생성하는것이 중요.



- 보호모드 커널은 부트 로더에 의해 0x10000에 로딩되어 있으며. 0x10000의 어드레스에는 512바이트 크기의 보호 모드 엔트리 포인터(EntryPoint.s) 코드가 있으니 C 코드는 0x10200 어드레스부터 시작할것임. 위에 그림은 그것을 표현한것임.

- 메모리에 로딩하는 어드레스를 지정하는 방법은
  - 링커스크립트 수정: 스크립트 파일의 '.text'섹션을  아래와 같이 수정함. 그러면 .data와 .bss같은 섹션은 자동으로 .text가 로딩되는 어드레스 이후로 계산되므로 다른 섹션들은 수정하지 않아도 됨.
      --- 생략 ---
      
      .text 0x10200 :
      {
        --- 생략 ---
      }
  - 커맨드라인으로 지정
    - x86_64-pc-linux-ld.exe -melf_i386 -Ttext 0x10200 -nostdlib Main.o -o Main.elf
      - -Ttext로 직접 지정해준것만 보면된다.
  - 엔트리포인트 역시 링커 스크립트 또는 커맨드 라인 옵션으로 지정할수있음. 링크 스크립트를 통해 지정하려면 스크립트파일의 ENTRY()부분을 수정하자.
      ENTRY(Main) - Main함수를 엔트리포인트로 지정
      SEARCH_DIR("/usr/cross/x86-64-pc-linux/lib");
  - 커맨드라인 옵션으로 지정하려면 x86_64-pc-linux-ld.exe -e Main Main.o -o Main.elf에서 -e옵션을 보면 된다.
  - 엔트리 포인트를 링커에 지정하는 직업은 빌드의 결과물이 OS에 의해 실행 가능한 파일 포맷(elf,pe)일때만 의미가 있음. MINTOS의 경우에는 그냥 링크시에 Warning을 피하기 위해 설정한것임.
  - 0x10000 어드레스에 존재하는 보호 모드 엔트리 포인트는 0x10200 어드레스로 이동하므로, C 코드의 엔트리 포인트를 해당 어드레스에 강제로 위치시킬 필요가 있다. 그래서 아래 두가지 순서를 조작해야한다.
    - 1. 오브젝트 파일 내의 함수간의 순서: C 소스파일을 수정하여 엔트리포인트 함수를 가장 상위로 옮겨줌.
      - 컴파일러는 특별한 옵션이 없는 한 소스파일에 정의된 함수의 순서대로 파일의 내용을 생성함.
    - 1. 실행 파일 내의 함수간의 순서: 엔트리포인트가 포함된 오브젝트 파일을 가장 앞쪽으로 옮겨준다.
      - 링커는 특별한 옵션이 없는 한 입력으로 주어진 오브젝트 파일의 순서대로 통합하여 실행 파일을 생성함.
  실행 파일을 바이너리 파일로 변환
  - 컴파일과 링크과정을 거쳐 생성된 실행 파일은 코드 섹션과 데이터 섹션 이외의 정보를 포함하므로 이를 제거하여 부트로더나 보호 모드 엔트리 포인트와 같이 순수한 바이너리 파일 형태로 변환해야함. 따라서 꼭 필요한 코드섹션과 데이터 섹션만 추출해야한다.
    - objcopy 프로그램 이용
  - objcopy는 실행 파일 또는 오브젝트 파일을 다른 포맷으로 변환하거나 특정 섹션을 추출하여 파일로 생성하주는 프로그램임.
    - -j, -S, -O 옵션만 사용하면 됨.
    - -j: 해당 섹션만 추출하는 옵션
    - -S: 실행파일에서 재배치 정보와 심볼을 제거하는 옵션. C언어 커널은 함수 이름이나 변수 이름을 사용할 일이 없으므로 제거.
    - -O: 새로 생성할 파일의 포맷 지정. 바이너리는 -O binary
    - x86_64-pc-linux-objcopy -j .text -j .data -j .rodata -j .bss -S -O binary Kernel32.elf Kernel32.bin
  - 혹은 링커스크립트의 OUTPUT_FORMAT() 항목과 SectionName 항목을 이용하는 방법도 있다.
    - OUTPUT_FORMAT("binary") - 출력 형식
    - .text, .data, .bss 섹션에 이름을 /DISCARD/로 교체하면됨.
    - 장점
      - 한 단계가 줄어든다 -> 빌드 속도 향상
    - 단점
      - ELF 파일을 통해 얻을수 있는 여러 가지 정보를 얻을수 없다.
      - 애초에 ELF -> binary로 변환하는 작업이 오래걸리지 않는다.

구현

- 코드 참고하셈 ㅇㅇ
- 01.Kernel32/Source/Types.h - 기본 데이터 타입, 자료구조
  - #pragma pack : 구조체의 크기 정렬에 관련된 지시어. 구조체의 크기를 1바이트로 정렬해 추가적인 메모리 공간 할당을 막음.
- 01.Kernel32/Source/Main.c
  - Main()함수는 보호 모드 엔트리 포인트 코드에서 최초로 실행되는 C 코드이며, 0x10200에 위치함.
  - Main()함수를 가장 앞쪽으로 위치시켜, 컴파일시에 코드섹션의 가장 앞쪽에 위치하게 함.
- Makefile
  - 이제 EntryPoint.s만이 아닌 여러 파일을 컴파일하고 링크해야함. 따라서 makefile을 더 편하게 수정할 필요가 있음.
  - .c파일을 자동으로 빌드 목록에 추가하기 위해 wildcard라는 기능을 이용.
    - CSOURCEFILES = $(wildcard Source/*c)
      - Source/*c: Source 디렉터리에 확장자가 .c인 모든 파일
      - wildcard: 디렉터리에 특정 패턴의 파일을 추출하는 함수
  - 이제 모든 c파일을 가져왔으니 이 파일들에 대한 빌드룰만 지정해주면 된다.
    - 파일 패턴에 동일한 룰을 적용한다.
    - .c -> .o로 변환된다면, 다음과 같이 써서 .c를 .o로 컴파일할수있다.
        %.o : %.c
        	gcc -c $<
    - %.c: .c확장자가 있는 모든 파일명
    - %.o: .o의 확장자로 생성
    - $< : dependency의 첫번째 항목.
  - 이제 .o파일을 링크할 파일 목록을 만든다. 이는 확장자를 .c에서 .o로만 바꿔주면 되므로 특정 문자를 치환하는 patsubst기능을 사용한다.
    - $(patsubst 수정할 패턴, 교체할 패턴, 입력문자열)
    - $(patsubst %.c, %.o, $(CSOURCEFILES))
  - 이제 C 커널 엔트리 포인트 함수를 가장 앞쪽에 배치하기 위해 엔트리 포인트 오브젝트 파일을 COBJECTFILES에서 맨 앞에 둬야한다.
    - subst(문자열 치환함수)를 사용하자. 아래는 Main.o파일을 COBJET파일의 가장 앞에 두는 명령어다.
        CENTRYPOINTOBJECTFILE = Main.o
        COBJECTFILES = $(patsubst %.c,%.o,$(CSOURCEFILES))
        COTHEROBJECTFILES = $(subst Main.o, , $(COBJECTFILES)) #COBJECTFILES에 있는 문자열중에 Main.o를 공백으로 치환
        Kernel32.elf: $(CENTRPOINTOBJECTFILE) $(COBJECTFILES) #Main.o 오브젝트 파일을 가장 앞쪽으로 이동.
        	x86_64-pc-linux-ld.exe -o $@ $^
    
  - 이와같은 규칙은 어셈블리어도 마찬가지이다.
  - 보호모드커널과 IA-32e 모드 커널에서 사용할 어셈블리어 파일은 .asm으로 생성할 예정이므로 이를 고려하여 수정하겠음.
    - 그냥 위에 .c를 .asm으로 바꾸기만 하면되고 gcc->nasm으로 바꿔주면 됨. 그리고 c 오브젝트 파일이랑 같이 링크되어야 하므로 이를 고려하여 컴파일 옵션을 설정해야함.(gcc는 ELF32 형태를 따르므로 -f ELF32로 하면됨.)
  - 그리고 .c파일이 참조하는 헤더파일도 makefile의 디펜던시에 기록해야하는데, 이는 gcc의 옵션중 -M옵션을 사용하면 자동으로 헤더 파일을 추출할수있음. 그리고 -MM을 사용하면 stdio.h와 같은 시스템 헤더 파일을 제외한 나머지 헤더 파일에 대한 의존관계를 출력할수있음.
  - 소스 파일별 헤더파일의 의존관계는 Dependency.dep같은 의존성 파일에 따로 저장할것임. 다음은 그 예다.
    - x86_64-pc-linux-gcc -MM Main.c Test.c > Dependency.dep
  - 그리고 이 의존성파일을 makefile에 포함해야하는데 이는 include로 해결하면 될것같지만, 초기 컴파일에 문제가 생기므로(include는 해당 파일이 없으면 에러를 일으킴) 현재 디렉터리를 검사해서 Dependency.dep 파일이 있을때만 포함한다. 이는 와일드카드와 조건문을 조합하면 된다.
      ifeq (Dependency.dep, $(wildcard Dependency.dep)) #wildcard 함수의 결과가 Dependency.dep와 같으면 endif까지의 구문 실행. wildcard Dependency.dep는 현재 디렉터리에 Dependency.dep 패턴이 있는 파일 목록을 가져옴.
      include Dependency.dep
      endif
  - Mint64 os의 커널 디렉터리는 Source와 Temp(임시)로 구분되며, 커널 빌드작업은 temp를 기준으로 수행됨.
    - 따라서 Dependency.dep파일의 내용과 경로를 같게하려면 make를 수행하는 디렉터리를 변경하는 옵션 -C를 이용하여 임시 디렉터리로 변경한후 수행한다.
    - 최종 결과물은 컴파일->링크->보호모드 엔트리 포인트와 바이너리로 변환된 C 커널 결합.
  - 자세한건 코드참고.
- 컴파일하면 실행이 안되는데, 이건 섹터의 크기 문제이다. 1섹터의 크기를 넘기때문에 2섹터로 설정해줘야하지만, 커널 코드 크기는 2섹터보다는 조금 작기때문에 로딩에 문제가 생긴다.
- 그래서 커널의 크기를 512바이트로 정렬하고 TOTALSECTORCOUNT를 업데이트 하는 이미지 메이커를 만들고 이를 cat 대신 사용할것임.

이미지메이커 개발

- TOTALSECTORCOUNT를 수정하기 위해 먼저 BootLoader.bin에서 TOTALSECTORCOUNT의 오프셋을 찾아보자.

    ⬢  00.BootLoader  master ⦿ xxd -g 1 BootLoader.bin
    00000000: ea 07 00 c0 07 02 00 b8 c0 07 8e d8 b8 00 b8 8e  ................

- c0 07 다음에 02 00이 있는데 여기가 섹터개수이다. 이제 나머지는 소스참고해라.


