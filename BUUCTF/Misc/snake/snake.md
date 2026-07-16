# snake

打开附件，发现是图片，一张蛇，吓死我了，先拿去kali分析一下，如图所示

![image-20260716194039679](C:/Users/Okami/Desktop/markdown/image/BUUCTF/image-20260716194039679.png)

一看就知道里面藏着zip文件，那就foremost分离一下，压缩打开发现有两个文件

![image-20260716194506190](C:/Users/Okami/Desktop/markdown/image/BUUCTF/image-20260716194506190.png)

打开key发现有base64

```
V2hhdCBpcyBOaWNraSBNaW5haidzIGZhdm9yaXRlIHNvbmcgdGhhdCByZWZlcnMgdG8gc25ha2VzPwo=
```

解码得到

```
What is Nicki Minaj's favorite song that refers to snakes?
```

翻译过来“尼基-米娜最喜欢哪首提到蛇的歌曲？搜索一下

![image-20260716194634716](C:/Users/Okami/Desktop/markdown/image/BUUCTF/image-20260716194634716.png)

其中cipher，要用serpent加密解密，打开网站，如下

![image-20260716194930238](C:/Users/Okami/Desktop/markdown/image/BUUCTF/image-20260716194930238.png)

很轻松就能看到flag了

```
flag{who_knew_serpent_cipher_existed}
```

