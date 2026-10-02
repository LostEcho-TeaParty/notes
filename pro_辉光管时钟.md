## 新的辉光管时钟
我想着给源源整一个新的辉光管时钟，不得不说，我学习电子设计这么长时间，最大的能力就是去做电子钟，之前有过成功的例子，这个应该不是那么难，不过这回还是在上回做的基础上做一些改进。我当前使用的原材料是大学毕业的时候买的8个辉光管，部分辉光管的驱动电路还在上面，我有点想直接利用这些材料，不过其面积有点大，还有就是需要考虑其可靠性，毕竟这么多年了。
### 升压电路
每回说到辉光管，第一步都是需要考虑这个，虽然网上已经有现成的升压模块了，但是我不想用，面子问题，做了这么长时间的电源了。而且上一次都是自己做的电源，这回当然不能比之前还要退步。
### 外壳
我早些时候买了一台激光雕刻机，本来是想自己在家里蚀刻电路板的，但是一直没有下决心去做，就闲下来了（还不如去买一台 3D 打印机），可以考虑用这个激光雕刻机用亚克力做外壳，但是目前从网上看到，可能只有用叠层的方法才可以做得好看些，否则的话，就会是一个透明方盒子。
还有一个想法，就是网上有卖那种单面透明的防水盒子，我看过有人用这个做了一个氛围灯，效果是相当的不错，完全可以考虑，可以当成首选方案。
### 主控
这个时钟是肯定要联网的，所以主控我有点想用 ESP32，这款国产芯片现在好火啊，听谢哥说还有一款 RISC-V 架构的芯片，如果没有意外的话，就考虑用它了，我还是对新的微控制器很有兴趣的，当然，可以先去了解一下，可能最后还是用回了 STM32。

### 辉光管
+ [Z570M (RFT)](https://www.tube-tester.com/sites/nixie/data/z570m/z570m.htm)
+ [IN – 12](https://download.mikroe.com/documents/datasheets/Nixie_IN-12B_datasheet.pdf)
+ [IN-12B](https://www.swissnixie.com/tubes/IN12B/)
+ [IN-12B nixie tube](https://tubes-store.com/product_info.php?products_id=39)
+ [Nixie Tester](https://www.swissnixie.com/nixietester/)
+ [How to Test a Nixie Tube](https://omnixie.io/how-to-test-a-nixie-tube.html)
