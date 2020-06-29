- 마이크로 블레이즈란, 마이크로블레이즈 임베디드 프로세서 소프트 코어를 의미한다. Xilinx FPGA 내에서 초기 FPGA 레지스터 셋팅 등의 목적으로 사용하는 Implementation용 최적화된 RISC(reduced instruction set computer)다. 작은 CPU라고 생각하자. Zynq는 ARM core가 임베디드 되어 있지만, 타 시리즈 FPGA에는 없기 때문에 이 것을 사용한다.

![Microblaze](https://github.com/Terry4055/FPGA_HW/micro.png)

- 구조
  - Program Counter는 CPU가 현재 실행하고 있는 Instruction 주소를 가르킨다.
  - Instruction Decode는 ILMB를 통해 읽어 드린 Instruction 즉 Instruction Buffer에 담긴 Instruction을 해석하여 CU 즉 Central Unit에게 넘긴다.
  - DLMB를 통하여, Data Register로 접근이 가능하며, 실질적인 FPGA Logic과는 M_AXI_DP를 통해 AXI4 또는 AXI4-Lite로 데이터를 주고 받는다.

- 마이크로 블레이즈는 먼저 VIVADO 블록 디자인에서 구성을 마치고, Export Hardware를 통하여 Hardware Platform을 추출하여 SDK로 이후 C작업을 한다.

- 주요 마이크로블레이즈 인터페이스
  - LMB : on-chip block RAM 접근 하는데 쓰이는 Synchronous Bus
  - DLMB : Data Interface, Local Memory Bus
  - ILMB : Instruction Interface, Local Memory Bus
  - M_AXI_DP : Peripheral Data Interface
  - DLMB,ILMB는 Local Memory Bus, Local BRAM Controller를 통해 True Dual Port RAM에 사용한다.

- SDK 구성
  - BSP(board Support Package)
    - I/O 즉 FPGA Logic부와 연결되는 부분에 대하여 동작이 가능케 하는 펌웨어 부이며 .mss 파일로 관리 된다.
  - Hardware Platform
    - VIVADO에서 Export하여 .hdf 파일로 관리 되며, Hardware IP의 Address 정보 등을 알수 있으며, 설정 가능
  - C 파일
    - 실질적인 코딩 제어 부
