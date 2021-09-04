# 【概要】

「MMDモーショントレース自動化キット」（略称：MMD自動トレース）は、ひとつのカメラで撮影された動画（単眼動画）から、3Dの人物モデルを検出・推定し、MMDモーションデータに変換するキットです。

3D人体関節位置データ(json)はUnity等、他のアプリケーションでもご利用いただけます。

MMD自動トレース挑戦の記録：https://www.upload.nicovideo.jp/garage/series/87034

MMD自動トレース配布：https://qiita.com/miu200521358/items/fb0a7bcf2764d7797e26

# 【使用技術・ライセンス】

姿勢推定：expose：独自ライセンス

　　　…　https://github.com/vchoutas/expose

　　　　　（fork）https://github.com/miu200521358/expose_mmd

　　　　　※非営利芸術利用可能。その他の使用、特に商業、ポルノ、軍事、または監視の目的での使用は禁止。

```
Choutas, Vasileios and Pavlakos, Georgios and Bolkart, Timo and Tzionas, Dimitrios and Black, Michael J.
Monocular Expressive Body Regression through Body-Driven Attention
European Conference on Computer Vision (ECCV): 2020
https://expose.is.tue.mpg.de

Pavlakos, Georgios and Choutas, Vasileios and Ghorbani, Nima and Bolkart, Timo and Osman, Ahmed A. A. and Tzionas, Dimitrios and Black, Michael J.
Expressive Body Capture: 3D Hands, Face, and Body from a Single Image
Proceedings IEEE Conf. on Computer Vision and Pattern Recognition (CVPR): 2019
```

人物追跡：lighttrack：MIT

　　　…　https://github.com/Guanghan/lighttrack

　　　　　(fork) https://github.com/miu200521358/expose_mmd/lighttrack

　　　　※非商用利用可能

```
Xiao, Bin and Wu, Haiping and Wei, Yichen
Simple Baselines for Human Pose Estimation and Tracking
ECCV(2018)

Chen, Yilun and Wang, Zhicheng and Peng, Yuxiang and Zhang, Zhiqiang and Yu, Gang and Sun, Jian
Cascaded Pyramid Network for Multi-Person Pose Estimation
CVPR(2018)
```

colab：miu200521358, Google：https://colab.research.google.com/

　　　…　https://github.com/miu200521358/motion_trace_colab

fork元の各制作者様に深く感謝いたします。

# 【ご自由にどうぞ】

生成したモーションに関して、以下の行為は自由に行って下さい

 - モーションの調整・改変
 - ニコニコ動画、Youtube、Twitter等へのモーション使用動画投稿
 - 進捗等で生成したモーションそのままを投稿することも問題ありません。
 - モーションの不特定多数への配布
   - **必ず踊り手様や各権利者様に失礼のない形に調整してください**

# 【ご協力をお願いします】

生成したモーションを利用される場合、お手数ですが以下の行為を行ってください。

 - クレジットへの記載を、テキストで検索できる形で記載お願いします。

```
　　ツール：MMD自動トレースv2
　　　作者：miu200521358
ライセンス：https://github.com/miu200521358/expose_mmd/wiki/MMD自動トレースv2-ライセンス・クレジット
```

 - ニコニコ動画の場合、MMD自動トレースコンテンツツリー用静画 (https://seiga.nicovideo.jp/seiga/im10660670) をコンテンツツリーに登録してください。
     - コンテンツツリーに登録していただける場合、テキストでのクレジット有無は問いません。
 - モーションを配布する場合、以下クレジットを同梱してください。 (記載場所不問)　
     - ver2.00より、子作品からのMMD自動トレースへのクレジット登録・コンテンツツリー登録は不要となりました。

```
配布のモーションは、「MMD自動トレースv2」を元に作成したものです。

キット作者連絡先：
　Twitter：https://twitter.com/miu200521358
　メール：garnet200521358@gmail.com

■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
【MMD自動トレースv2】
-------------------------

https://github.com/miu200521358/expose_mmd

Choutas, Vasileios and Pavlakos, Georgios and Bolkart, Timo and Tzionas, Dimitrios and Black, Michael J.
Monocular Expressive Body Regression through Body-Driven Attention
European Conference on Computer Vision (ECCV): 2020
https://expose.is.tue.mpg.de

Pavlakos, Georgios and Choutas, Vasileios and Ghorbani, Nima and Bolkart, Timo and Osman, Ahmed A. A. and Tzionas, Dimitrios and Black, Michael J.
Expressive Body Capture: 3D Hands, Face, and Body from a Single Image
Proceedings IEEE Conf. on Computer Vision and Pattern Recognition (CVPR): 2019

Xiao, Bin and Wu, Haiping and Wei, Yichen
Simple Baselines for Human Pose Estimation and Tracking
ECCV(2018)

Chen, Yilun and Wang, Zhicheng and Peng, Yuxiang and Zhang, Zhiqiang and Yu, Gang and Sun, Jian
Cascaded Pyramid Network for Multi-Person Pose Estimation
CVPR(2018)
■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
```

# 【ご遠慮ください】
生成したモーションに関して、以下の行為はご遠慮願います

 - 自動生成したモーションのまま不特定多数に配布する行為
 - モーションの完全自作発言
 - 各権利者様のご迷惑になるような行為
 - 営利目的の利用（ExPose・lighttrackライセンスに準ずる）
 - いわゆる「紳士物」（R-18相当）作品への利用（ExPoseライセンスに準ずる）
 - 軍事目的の利用（ExPoseライセンスに準ずる）
 - 他者の誹謗中傷目的の利用（二次元・三次元不問）
 - その他、公序良俗に反する作品への利用

# 【免責事項】

 - 自己責任でご利用ください
 - キット使用によって生じたいかなる問題に関して、作者は一切の責任を負いかねます

この記事は、どなたでもリンクを貼ってご利用いただけます。

文字数節約にどうぞｗ