- CGS(Code Group Synchronization)
  1. FPGA가 ADC에게 Sync신호 Low를 보낸다 : 동기화 요청
  2. ADC는 FPGA에게 /K28.5/ 즉 K 캐릭터를(Control 심볼, 16진수 표현은 0xBC) 보내고, 다음 심볼에서 스크램블이 해제 된다.
  3. 적어도 4개의 연속적인 /K28.5/ 심볼을 에러 없이 FPGA가 받으면, Sync신호를 High로 ADC에게 보낸다. 이 때, FPGA는 적어도 4개의 8b/10b 캐릭터들을 에러없이 받아야만 한다.
  4. CGS 끝! ILAS(Initial Lane Aligment)로 넘어가게 된다.

- ILAS PHASE
  - RX가 Link로 부터 Lane들을 정렬하고, RX가 Link 파라미터를 Verify 하게끔 '4개의 멀티프레임'이 Tx로부터 전송되어 받는다. 4개의 연속적인 멀티프레임.
  - 스크램블 On,Off에 상관없이 ILAS는 스크램블 없이 전송된다.
  - SYNC가 High가 된 이후에 ILAS PHASE가 시작된다.
  - TX가 내부적으로 Full Multiframe 한개를 Tracking 한 후에 4개의 멀티프레임들이 전송된다.
  - 멀티프레임 1,3,4에는 Dummy Sample Ramp Data가 전송된다.
  - 멀티프레임 2에는 14개의 Octects로 구성된 Link Config Parameter가 전송된다.
  - 이 후 Data Phase가 진행된다.

- FACI(Frame Alignment Character Insertion)
  - FACI는 Frame Clock과 Multiframe 클럭을 모니터링 하기 위해 /F/, /A/를 TX가 보낸다. Disable 가능

위 내용까지 Subclass 0

<Subclass 1>
- Deterministic Latency
  - F*K가 적절히 tx encode time, line propagation time, rx decode time보다 크면, 받아진 데이터는 다음 LMFC 전에 Rx의 Serdes를 통과하게 된다. Rx는 그 데이터를 FIFO(다음 LMFC 바운더리에서 데이터를 꺼내는)로 통과시킨다. Tx의 Serdes 입력부터 Rx FIFO 출력까지의 고정된 시간이 'Deterministic Latency'!
- LMFC(Local Multiframe Counter)
  - 끊임없이 0부터 (F*K - 1)까지 카운팅 한다. Subclass 1에서는 Tx와 Rx LMFC를 리셋하고 타이밍을 맞추기 위해 SYSREF 신호가 필요하다.