### 项目展示
### 一。物理架构图
![物理架构图](https://github.com/15130140362/savePictureAndOther/blob/master/recordanalyse/%E7%89%A9%E7%90%86%E6%9E%B6%E6%9E%84%E5%9B%BE.jpg)
### 二。数据流过程分析
* 2.1  数据采集过程分析
![数据处理过程](https://github.com/15130140362/savePictureAndOther/blob/master/recordanalyse/%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E8%BF%87%E7%A8%8B%E5%9B%BE%E7%89%87.png)
流程图如上所示：
* 1.车辆信息Json数据包导入Kafka集群中，并在此对经纬度不符合要求的数据进行过滤，将正确的数据存入一个Topic中，将错误的数据存入redis中的error关键字中，并且我们将已过滤的数据也存入redis中。
* 2.Redis把从Kafka中得到的数据缓存，我们在这用的是一开始的方法没有对消息进行订阅发布。
* 3.Redis将数据存入Hbase,供Spark进行数据的分析，同时也提供前端的调用。
* 4.Spark对数据进行读取和处理，并将处理后的分析结果存入Hbase中。
* 5.Web前端进行过车统计，错误数据，过车次数，两车相遇次数的查询展示，并进行轨迹重现的百度地图演示。
### 软件功能
### 1.地点过车统计
* 输入placeid和eid进行查询：
![过车统计](https://github.com/15130140362/savePictureAndOther/blob/master/recordanalyse/%E8%BF%87%E8%BD%A6%E7%BB%9F%E8%AE%A1.jpg)
* 查询结果为这辆车在这个地点的经过信息。
### 2.轨迹重现
![轨迹重现](https://github.com/15130140362/savePictureAndOther/blob/master/recordanalyse/%E8%BD%A8%E8%BF%B9%E9%87%8D%E7%8E%B0.jpg)
* 从数据库中查询出来的车辆的轨迹信息导入js脚本显示在百度地图上，进行轨迹动态回放。
### 3.地点过车次数：
![过车次数](https://github.com/15130140362/savePictureAndOther/blob/master/recordanalyse/%E8%BF%87%E8%BD%A6%E6%AC%A1%E6%95%B0.jpg)
* 查询的结果为这个地点的总共的过车次数。
###  4.两车相遇次数
![两车相遇次数](https://github.com/15130140362/savePictureAndOther/blob/master/recordanalyse/%E4%B8%A4%E8%BD%A6%E7%9B%B8%E9%81%87%E6%AC%A1%E6%95%B0.jpg)
* 查询的结果为两辆车的相遇次数。
### 5.错误数据展示
![错误数据](https://github.com/15130140362/savePictureAndOther/blob/master/recordanalyse/%E9%94%99%E8%AF%AF%E6%95%B0%E6%8D%AE.jpg)
* 将kafka过滤出来的错误数据查询出来展示在前端：