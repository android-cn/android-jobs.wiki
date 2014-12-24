如何添加职位及职位添加规范
==========  
###一. 如何添加新职位
点击右上方的`Fork`按钮 Fork 一份到自己的 GitHub  
按照下面规范的两步添加好职位后，点击项目主页`Branch`旁边绿色的`Compare and Review`按钮提交即可  
更具体可见：[Creating a pull request](https://help.github.com/articles/creating-a-pull-request/)  

###二. 职位添加及编辑规范
####1. 添加职位详情文件  
在 [首页](https://github.com/android-cn/android-jobs#android-%E5%85%A8%E5%9B%BD%E8%81%8C%E4%BD%8D%E5%88%97%E8%A1%A8--) 对应`城市文件夹`内按照 [XX 公司 Android.md](https://github.com/android-cn/android-jobs/blob/master/%E5%85%B6%E4%BB%96--JD/XX%20%E5%85%AC%E5%8F%B8%20Android.md) 规范新建自己职位介绍的 md 文件
####2. 首页职位列表添加内容  
在 [首页](https://github.com/android-cn/android-jobs#android-%E5%85%A8%E5%9B%BD%E8%81%8C%E4%BD%8D%E5%88%97%E8%A1%A8--) 对应`城市表格`内添加一行内容，该行包含四列，每列内容如下

**第一列：**公司名  

**第二列：**职位介绍和链接，格式为`[职位名](职位链接)`  
职位链接即为上面添加的职位详情链接  

**第三列：**一句话诱惑，请认真填写吸引你未来的伙伴，我会在 [微博 Trinea](http://weibo.com/trinea) 上用这句话进行转发  

**第四列：**联系人信息和有效期，格式为`[邮件](mailto:邮件 "有效期至 YYYY-MM-DD")`   

每列以 `|` 分割，一行整体示例如下：
```xml
安居客 | [Android 开发](https://github.com/android-cn/android-jobs/blob/master/%E4%B8%8A%E6%B5%B7--JD/%E5%AE%89%E5%B1%85%E5%AE%A2%20Android.md) | 13薪 季度奖金 足够成长空间 | [trinea.cn+job@gmail.com](mailto:trinea.cn+job@gmail.com "有效期至 2015-12-31")
```
效果如下：

公司  | JD 地址 | 一句话诱惑 | 联系人 
:------------- | :------------- | :-------------  | :-------------  
安居客 | [Android 开发](https://github.com/android-cn/android-jobs/blob/master/%E4%B8%8A%E6%B5%B7--JD/%E5%AE%89%E5%B1%85%E5%AE%A2%20Android.md) | 13薪 季度奖金 足够成长空间 | [trinea.cn+job@gmail.com](mailto:trinea.cn+job@gmail.com "有效期至 2015-12-31")
第一列若超过5个字或10个字符请简写  
第二列若职位名超过10各自或20字符请简写  
第三列请不要超过32个字或64个字符  
####3. Commit message  
提交的 message 请用 `Add 支付宝 JD` 及 `Update 支付宝 JD` 类似格式  
####4. 默认请在表格最后另起一行添加，不允许插入或修改其他人信息，特殊情况请想办法联系我  
