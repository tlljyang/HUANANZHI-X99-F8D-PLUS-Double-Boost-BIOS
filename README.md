# HUANANZHI-X99-F8D-PLUS-Double-Boost-BIOS
华南只有单CPU降压的BIOS，不提供双CPU降压的BIOS。所以这里开一个自制的BIOS。
## 快速使用
这里提供fpt（MS-DOS）强刷。也可以用fptw或者AFU工具。
MS-DOS怎么装，装完怎么做请自行搜索。Rufus可以制作临时的MS-DOS启动U盘。
## 思路
跟单路自制鸡血的思路相同，就是S3TurboHack要在右上角切到DXE模式。两个CPU可根据需要调整到不同的降压等级。
其他配置（休眠这一块华南已经调好了，不用再调整）也还是在AMIBCP里面调整，这里保持出厂，可自行定制。
（注意：上电自启在新唐NCT5532D那个SuperIO自己的选项卡中）
## 注意事项
- fptw强刷，刷之前记得备份。
- 删了一个微码，尽量不要拿E7或者V4的CPU刷这个。
