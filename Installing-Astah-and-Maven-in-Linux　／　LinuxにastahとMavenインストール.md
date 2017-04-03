-------------------------------------------------------------------------------------------.
### English
To install Astah use the following steps:

1) Install the Oracle JDK 8.
2) Download the .deb of Astah.
3) Use the command $sudo dpkg -i <PathTo.deb/.deb>.
4) Run $astah-pro.

To install Maven use the following steps:

1) Download Maven using $sudo apt-get install maven.
2) Set the JAVA_HOME using $export JAVA_HOME=jdk-install-dir. If you're having trouble finding where the jdk is installed try using $export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-amd64de
3) Add Maven to the PATH with $export PATH=$JAVA_HOME/bin:$PATH.
4) The command $mvn --version should give you information about the Maven installation in your computer. If you configured anything wrong you will get an error message.

-------------------------------------------------------------------------------
### 日本語

astahにおいてインストール

１）「Oracle JDK 8」をインストールします。

２） astahの「.deb」をダウンロードします。

３）「$sudo dpkg -i <PathTo.deb/.deb>」のコマンドを使います。

４）「$astah-pro」を運転します。
	
Mavenにおいてインストール

１）「$sudo apt-get install maven」でMavenをダウンロード。

２）「$export JAVA_HOME=jdk-install-dir」で「JAVA_HOME」を決める。jdkのインストールパスを見つける考えものがあれば
    「$export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-amd64de」を使うようにしてください。

３）「$export PATH=$JAVA_HOME/bin:$PATH」でパスにMavenを加える。

４）「$mvn --version」でMavenインストールの情報を手に入れる。
    不可のコンフィギュレーションのようになったらエラーメッセージを受ける。



