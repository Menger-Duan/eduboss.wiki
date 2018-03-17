https://issues.sonatype.org/secure/Dashboard.jspa

创建Issues

Group Id：域名反转logintest.xiaojiaoyu100.com   com.github.menger-duan

等待审核  


上传前需要进行GPG签名
windows下载  https://www.gpg4win.org/download.html
获取key  passphrase需要记住
gpg --gen-key

gpg --list-keys

上传到第三方的key验证库
gpg --keyserver hkp://subkeys.pgp.net --send-keys B15C5AA3


xml修改
snapshot快照仓库和release公布仓库
pom.xml

<parent>
        <groupId>org.sonatype.oss</groupId>
        <artifactId>oss-parent</artifactId>
        <version>7</version>
</parent>

<licenses>
    <license>
        <name>The Apache Software License, Version 2.0</name>
        <url>http://www.apache.org/licenses/LICENSE-2.0.txt</url>
        <distribution>repo</distribution>
    </license>
</licenses>
 
<scm>
    <url>https://github.com/397090770/flink-elasticsearch2-connector</url>
    <connection>git@github.com:397090770/flink-elasticsearch2-connector.git</connection>
    <developerConnection>https://www.iteblog.com</developerConnection>
</scm>
 
<developers>
    <developer>
        <name>iteblog</name>
        <email>wyphao.2007@163.com</email>
        <url>https://www.iteblog.com</url>
    </developer>
</developers>

<distributionManagement>

     <repository>

        <id>releases</id>

       <name>Nexus Release Repository</name>

        <url>https://oss.sonatype.org/service/local/staging/deploy/maven2</url>

     </repository>

     <snapshotRepository>

        <id>snapshots</id>

        <name>Nexus Snapshot Repository</name>

        <url>https://oss.sonatype.org/content/repositories/snapshots</url>

     </snapshotRepository>

 </distributionManagement>


maven  settings.xml

<server>
     <id>pom.xml里distributionManagement  id</id>
     <username>Sonatype网站的账号</username>
     <password>Sonatype网站的密码</password>
</server>

mvn clean deploy -P sonatype-oss-release -Darguments="gpg.passphrase=设置gpg设置密钥时候输入的Passphrase"


https://oss.sonatype.org/#stagingRepositories

open -> closed -> release -> drop

查看是否成功
https://oss.sonatype.org/content/groups/public/

中央库搜索
https://search.maven.org
