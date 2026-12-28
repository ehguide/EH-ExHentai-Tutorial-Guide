# E站 Cookie 登录是什么？igneous 怎么生成

里站权限靠一组 Cookie 维持：ipb_member_id、ipb_pass_hash、igneous。前两个来自论坛登录，igneous 需要登录后实际打开一次 https://exhentai.org/ 才会生成。

## 安全线
ipb_pass_hash 等同密码。任何人让你把 Cookie 三个值发过去，都是在要你的账号。正常排查只需要自己看。

白屏时按[白屏排查](white-screen.md)清站点数据、重登论坛、再打开里站。


> 不想等审核、也不想自己排查网络和 Cookie 的，现成里号在 [exhentai.us.ci](https://exhentai.us.ci/)，下单前看商品说明。
