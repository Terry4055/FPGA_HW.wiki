1. 표준
   - Data Converter(ADC&DAC)와 Logic Device(FPGA & ASIC) 간의 데이터 직렬 인터페이스
   - Deterministic Latency 획득 (by using Sysref)
   - 8b/10b Encoding for Serdes 동기화, Clock Recovery, DC Balance 등이 쓰임ㅂ1
   - Serdes와 CML(Current Mode Logic)이 섞인 물리적 인터페이스라 보면 된다.
2. 장점
   - PCB에서 인터페이스 면적을 줄인다.
   - 줄어든 Package 사이즈
   - 큰처리량에 대한 필적할만한 파워
   - 심플화 된 인터페이스 타이밍
3. Costs(댓가)
   - 증가된 인터페이스 Latency 
       - 탄성 버퍼의 영향 / 탄성 버퍼 : 정보스트림에 딜레이를 추가 하여, 전체 Lane에 대한 전체 지연을 고정된 값으로 만든다.
   - 증가된 FPGA 로직 복잡성 / 라인센스 가격
4. 계층 구조(Tx)
   - Transport Layer
       - ADC나 DAC의 병렬 데이터를 직렬 데이터로 매핑 하는 계층
   - Scarambler(optional)
       - 
   - Link Layer
   - Physical Layer