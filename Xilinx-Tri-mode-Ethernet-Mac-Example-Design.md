1. 구성
  - Data Generator <--Axi-stream--> FIFO <--Axi-stream--> Tri-mode Ethernet MAC IP <--RGMII--> Ethernet Trasceiver <--MDI 1000 Base-T--> RJ45 Connector

2. 중요 내용
  - RGMII(Reduced Gigabit Media Independent Interface) : GMII에 비해 Pin Count가 50%로 줄어든 DDR Flip Flop 방식 인터페이스
  - Tri-mode Ethernet MAP IP
    - 10/100/1000 Mb/s Ethernet MAC, 10/1000Mb/s Ethernet MAC, 1Gb/s Ethernet MAC, 2.5Gb/s Ethernet MAC 지원
    - 반이중, 전이중 동작 지원
    - 2개 Main Physical Standards
      - BASE-T : twisted pair cabling system을 사용한 copper standard(SGMII, RGMII, MII, GMII with 10/100/1000bps)
      - BASE-X : short & long 파장 레이저를 사용한 Fiber optical physical standard(PCS/PMA or SGMII with 1G/2.5Gbps)    