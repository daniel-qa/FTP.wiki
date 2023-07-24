* 被动模式
```
#使用被动模式
pasv_enable=YES
#指定被动端口设置
pasv_min_port=4000
pasv_max_port=4005
#指定被动模式使用的IP
pasv_address=x.x.x.x
pasv_promiscuous=YES
```
ex:
```
pasv_enable=YES

pasv_min_port=1024
pasv_max_port=1064
pasv_address=47.52.17.240

pasv_promiscuous=YES
```


### 主動與被動模式 (POST 與 PASV )


* **PORT（主动）方式的连接过程是**：
客户端向服务器的FTP端口（**默认是21**）发送连接请求，服务器接受连接，建立一条命令链路。当需要传送数据时，**客户端在命令链路上用PORT命令告诉服务器**：“**我打开了XXXX端口，你过来连接我**”。于是**服务器从20端口向客户端的XXXX端口发送连接请求**，建立一条数据链路来传送数据。

* **PASV（被动）方式的连接过程是**：
客户端向服务器的FTP端口（默认是21）发送连接请求，服务器接受连接，建立一条命令链路。当需要传送数据时，**服务器在命令链路上用PASV命令告诉客户端：“我打开了XXXX端口，你过来连接我”**。于是客户端向服务器的XXXX端口发送连接请求，建立一条数据链路来传送数据。

从上面可以看出，**两种方式的命令链路连接方法是一样的，而数据链路的建立方法就完全不同**。而FTP的复杂性就在于此。

* 設定被動模式使用 port 

  設定檔檔加入 **pasv_min_port** 及 **pasv_max_port** 兩個參數可限縮被動模式使用的 port 區間。

```
pasv_min_port=30000
pasv_max_port=31000
```

  兩種模式各有優缺點，**主動模式對伺服器來說比較安全**，**但對用戶端來說卻是可能帶來危險**，因此很可能被用戶端的防火牆所阻擋了。

  使用被動模式雖然解決了用戶端的問題，但相對的伺服器必須開啟一定範圍的通訊埠供用戶端連線，好在目前絕大部分的 FTP 伺服器軟體，皆可以由管理者決定開啟哪些範圍的通訊埠。


[FTP 主動模式與被動模式](https://matis.pixnet.net/blog/post/22918494)


* 打開/關閉 passive mode
  
  **passive** 指令，可打開/關閉 passive mode

* Client/ Server 的互動
```
一個主動，另一個就要被動

伺服器為 passive mode時，ftp client 就要設為主動，才能正常上傳檔案
```

## [VSFTP](https://github.com/daniel-qa/FTP/wiki/VSFTP)


FTP协议有两种工作方式：PORT方式和PASV方式，中文意思为主动式和被动式。


### Ftp client tool

首先執行安裝Filezilla FTP Client的安裝指令
```
sudo apt-get install filezilla
```
