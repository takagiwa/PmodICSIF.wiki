Welcome to the PmodICSIF wiki!

# Next update

* Change signal level converter to SN74LVC1T45DBVR to be more simple circuit. It also changing duplex to half (on Pmod connector).
* Increase number of channels from two to four.
  * if possible, two are for HV (direct from VH connector), two are for MV (via regulator).
    * if possible, change colors of connectors by voltage.
* Move ICS signal protection (pull up and zener diode) near ICS connectors.
* Change SMD resistors and capacitors from 1206 size to 0805 size.
* Add pull-up on Pmod side signal.
* Add mount holes
* Change foot print of C3, D4 and D5.
* Change servo motor connector from pin header to ZH type.

# which is better ideas?

## Half duplex or Full duplex

Change to half duplex on Pmod connector and make four independent ICS ports or keep full duplex (easy for FPGA side) and two independent ICS ports.

I think four ICS ports makes long board. It is weak mechanically.

## Where 7805 put on

Move 7805 to another board and distribute multiple ICS interface board. In other words, remove 7805 and add +5V (ICS signal power source) connector. Or keep 7805.

# Reference

RCB-4HV なんかは1コネクタあたりサーボは4個までを想定している模様。

想定サーボは KRS-2552RHV ICS と KRS-3204 ICS 。

## Power supply for servo motors

消費電力は最大 1.3A (HV) と 2.2A (MV)。パターン設計でおおざっぱに 1A = 1mm らしいので、4個ずつを想定するならワースト 8.8mm を想定しないといけない。でも ZH コネクタはピン間 1.5mm 。
プリメイド AI の場合はほとんどその 1.5mm 幅一杯で配線しているから、それを信じて同じように配線するしかない。

そもそも MV 系統と HV 系統で電源電圧チェックしなければいけない。違ったら、こちらも2系統ずつでも電源レギュレータを置かないと。
多分 7.4V 以下に抑えるレギュレータが載ってる。7.4V で、4個ずつを2系統、ワーストで 8.8A。無茶。

TPS565201DDCT は一応、7V 5A 出力が可能な FFT 内蔵 DC-DC コンバータ。モーターに使ってもいいのかはわからない。
http://www.tij.co.jp/product/jp/TPS565201

プリメイドAI には ALPHA & OMEGA SEMICONDUCTOR 社 www.aosmd.com の AOZ1094AI が実装されていて、5A 出力 Simple Buck Regulator とされてたけど、製造終了で代替品無し。
https://twitter.com/beam8000/status/1148928695542804480
これであれば、TI の石でもまあ悪くはなさそう。

## Power supply for 5V signal

サーボ側の情報が無い。

プリメイドAI の場合、使われているプロセッサの USART からは TI のレベルコンバータ TXS0102 を通して通信している模様。Continuous output current が 50mA とされているので、サーボの駆動電流はこれを参考にするしかない。

HV14個、MV 11個をこのレベルコンバータで駆動している計算になる。
今度使う予定の SN74LVC1T45 も駆動電流は同じ模様。というか電源電流がどちらも 100mA 。

4系統になるから 400mA 吐き出せる 5V レギュレータがあればいい、という計算か。
こっちも SOP 的なパッケージにして取り付けを簡単にしたい。



