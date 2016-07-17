首先我们是可以得到图片 url 的，类似这样的：

`http://image-10028115.file.myqcloud.com/uploads/89acc77b29b5ce44cb399bcb71bc0ca6`

这是一个在 cos 中的文件地址，通过使用 `yaqrcode` 这个 npm 库，我们将这个地址转换成二维码图片的 base64 表示，然后在页面中展示这个图片出来。

![image](https://cloud.githubusercontent.com/assets/1147375/16900540/df6abd6a-4c59-11e6-9ba3-44623275456a.png)

![image](https://cloud.githubusercontent.com/assets/1147375/16900543/030bc5f2-4c5a-11e6-8603-e1115ca20e36.png)

这时，我们可以通过微信来扫描这段二维码，直接访问这个图片