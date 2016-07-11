## step0. 我可以用用户名和密码进行登录

> 此步骤代码在 https://github.com/qcourse/node-project-9/tree/e3b5a6fb501c9419634e16a897b8f8b515e96cc2 可见

这一步中，我们使用简单的 http basic auth 进行登录验证。

`config.js` 中，我们定义了两个用户，分别是 

![](https://cloud.githubusercontent.com/assets/1147375/16727467/c75d5cb6-4793-11e6-84a0-df2866da7fcc.png)

在 `https://github.com/qcourse/node-project-9/blob/master/middleware/auth.js` 的 `userAuth` 函数中，我们通过 `basic-auth` 这个 npm 包，把用户的请求解析出用户名与密码，然后与 config.js 中的用户名密码进行匹配，当匹配完成时，允许用户的访问；当匹配不完成时，拒绝并引导用户重新输入。

默认情况下，访问我们的页面会出现一个提示框

![](https://cloud.githubusercontent.com/assets/1147375/16727531/22dc7518-4794-11e6-8910-b109c72d66c2.png)


输入正确用户名密码即可登录成功。

![image](https://cloud.githubusercontent.com/assets/1147375/16727676/c543bdb6-4794-11e6-8f89-983cd40181d1.png)