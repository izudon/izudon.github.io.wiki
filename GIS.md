# 基礎

## 標高

### ジオイドとは

* [ジオイドとは | 国土地理院](https://www.gsi.go.jp/buturisokuchi/grageo_geoid.html)  
  （平均海面を地球重力方向を法線としつつ延長することで得られる面）

[![](https://images-na.ssl-images-amazon.com/images/P/4022598522.09._PC__.jpg)]()

### 標高とは

**ジオイドから** 地表面までの距離。

* 水準測量の時代には、  
  「平均海面から測って地表面が重力逆方向にどれだけ離れているか」が「標高」だった。
* 現代では航空機による重力測定からジオイド面を算出し（国土地理院の仕事）、  
  同様に地表面の位置をGNSSで測って、ジオイド高を差し引くことで求める。
  1. 航空機はGNSSで自らの位置を知りながら重力の向きと大きさを測定。
  1. 潮汐力等を差し引いて、準拠楕円体上各点の重力ベクトルが求まる。
  1. 平均海面をこの重力ベクトルと直行するように延長してジオイドとなる。

[![](https://www.gsi.go.jp/common/000207803.png)](https://www.gsi.go.jp/buturisokuchi/grageo_geoid.html)

* 2023.05.24
  * [全国の標高新基準、公開へ　自動運転など対応―国土地理院：時事ドットコム](https://www.jiji.com/jc/article?k=2023052400938&g=eco)
  * [標高の測り方を一新していきます―4年間にわたる国内初の全国の航空重力測量が終了― | 国土地理院](https://www.gsi.go.jp/buturisokuchi/buturisokuchi_202305.html)


## 測地系

### 図法（投影法）- map projection

* [List of map projections - Wikipedia](https://en.wikipedia.org/wiki/List_of_map_projections)
  （[地図投影法の一覧](https://ja.wikipedia.org/wiki/地図投影法の一覧)）
  * 120 [Equirectangular projection - Wikipedia](https://en.wikipedia.org/wiki/Equirectangular_projection)
    （[正距円筒図法](https://ja.wikipedia.org/wiki/%E6%AD%A3%E8%B7%9D%E5%86%86%E7%AD%92%E5%9B%B3%E6%B3%95)）
  * 1569 [Mercator projection - Wikipedia](https://en.wikipedia.org/wiki/Mercator_projection)
    （[メルカトル図法](https://ja.wikipedia.org/wiki/%E3%83%A1%E3%83%AB%E3%82%AB%E3%83%88%E3%83%AB%E5%9B%B3%E6%B3%95)）
  * 2005 [Web Mercator projection - Wikipedia](https://en.wikipedia.org/wiki/Web_Mercator_projection)
    by Google

### [準拠楕円体](https://ja.wikipedia.org/wiki/地球楕円体)

* [ベッセル楕円体 - Wikipedia](https://ja.wikipedia.org/wiki/%E3%83%99%E3%83%83%E3%82%BB%E3%83%AB%E6%A5%95%E5%86%86%E4%BD%93)
  * 欧州における測量成果から導き出した楕円体。  
    ゆえに、ユーラシア大陸におけるジオイド曲線によく一致する。
  * 明治に始まる日本の測量でも長く用いられていた。
* [GRS80 - Wikipedia](https://ja.wikipedia.org/wiki/GRS80)
  * 衛星測量を前提として定義された回転楕円体。WGS84 の前身。
* WGS84 = 現代の事実上の標準
  * 地球を、地球重心を中心とした回転楕円体とし、  
    赤道半径と曲率をそれぞれ・・・と定義。


### 測地系

実際に観測される経緯度から地殻変動分を差し引くやりかたのこと。

* 地球上の各点は地殻変動により毎年１ｃｍ程度ずつ移動している。
  * [GNSS(GPS)連続観測 | 国土地理院](https://www.gsi.go.jp/antarctic/11.html)
  * [GPS連続観測から得られた電子基準点の地殻変動 | 国土地理院](https://www.gsi.go.jp/chibankansi/chikakukansi40005.html)  
    * 大規模地震ではメートル単位でずれる。
    * 東日本大震災では最大5.3メートル動いた。
* このため、地図上では「同じ」であるはずの点（測地基準点など）の、  
  観測される経緯度が年ごとに違うということがおこる。
* このため、各国は法律で、実測経緯度から地殻変動分を差し引くことを定め、  
  地図を毎年作り替えなければならない手間を省いている。  
  この補正のしかたを「測地系」という。
* 2023年７月現在では、日本では「日本測地系2011」というものが用いられている。

[日本の測地系 | 国土地理院](https://www.gsi.go.jp/sokuchikijun/datum-main.html)

#### 基準点測量時代は・・・

* 基準点測量時代は、経緯度原点や、水準原点を定め、  
  そこを基準として測っていった水準点網・基準点網を基準に、  
  目的とする点の相対的な位置を求め、その成果から、  
  回転楕円体上に落とすなどして、経緯度・標高を求める、  
  そのやり方のことだった。


### 標準化

* [ITRF](https://en.wikipedia.org/wiki/International_Terrestrial_Reference_System_and_Frame) - [国際地球基準座標系 - Wikipedia](https://ja.wikipedia.org/wiki/%E5%9B%BD%E9%9A%9B%E5%9C%B0%E7%90%83%E5%9F%BA%E6%BA%96%E5%BA%A7%E6%A8%99%E7%B3%BB)
  * 全球的に定義した「測地系」。  
    数年に１回のペースで更新している。
    * 欧州の標準化団体
      [IERS](https://en.wikipedia.org/wiki/International_Earth_Rotation_and_Reference_Systems_Service)
      がメンテしている。
    * ちなみに「日本測地系2011（JDG2011）」は、  
      ITRF94 と ITRF2008 を、貼り合わせたもの。
* [EPSG](https://en.wikipedia.org/wiki/EPSG_Geodetic_Parameter_Dataset)
  * 測地系にとどまらず、地球楕円体の定義など、  
    測地にまつわる様々な「決めごと」に通し番号を振って、  
    言語や国籍が違っても話が通じやすいようにしている。
    * EPSG:4326 - 準拠楕円体「WGS 84」のこと。
    * EPSG:3857 - ウェブメルカトル図法のこと。
    * EPSG:7789 - 測地系「ITRF 2014」のこと。


### [CRS](https://en.wikipedia.org/wiki/Spatial_reference_system)（座標参照系）

「経緯度」や「南北方向・東西方向にそれぞれ測ったリアルな距離」など、  
２次元の数値がどこを原点にしてどういう単位で（度 or メートル 等）  
測られたものなのかを示す通し番号。

* [第1回　座標参照系（CRS）とは？](https://www.aeroasahi.co.jp/fun/column/19/#)
* [第2回　座標参照系（CRS）とは？ - QGIS での CRS の選び方 -](https://www.aeroasahi.co.jp/fun/column/20/)
* [第3回　座標参照系（CRS）とは？ - プロジェクトの CRS を地理座標系にすると -](https://www.aeroasahi.co.jp/fun/column/23/)

ＩＴ機器では観測成果は最終的にはモニタ上のＸＹ座標となるため、  
測地系に加え単純な直交座標系への変換ルール（図法）をも加えて、  
通し番号を振ったもの。
