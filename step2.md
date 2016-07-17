我们通过 project-4 的 /list 接口，取出我们刚才上传的图片列表。

![image](https://cloud.githubusercontent.com/assets/1147375/16900401/92050632-4c56-11e6-832c-bbbcf55aff00.png)

![image](https://cloud.githubusercontent.com/assets/1147375/16900388/607b8faa-4c56-11e6-997d-83329579920b.png)

然后，再前端页面中，渲染出来，代码见：view/list.ejs

![image](https://cloud.githubusercontent.com/assets/1147375/16900408/c0555e2e-4c56-11e6-96c4-9cc7fcb5c38d.png)

![image](https://cloud.githubusercontent.com/assets/1147375/16900417/ed02ce7a-4c56-11e6-8ac6-06142ad06105.png)

project-4 的 /list 接口还可以接收 search 参数，于是我们可以将图片信息中的所有 labels 都展示出来，带上如 `?search=tagname1` 这类的参数。点击后，我们就可以查看只包含该标签的图片列表。

![image](https://cloud.githubusercontent.com/assets/1147375/16900428/1951dc00-4c57-11e6-9a5b-7b176d1b359b.png)

