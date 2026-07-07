# Spring JPetStore 研修用リポジトリ

このリポジトリは、Spring JPetStore サンプルアプリケーションの研修用コピーです。
実行に必要な手順をまとめ、環境依存ファイルをリポジトリに含めないように整理しています。

## 概要

- Spring MVC と Struts の両方を含む Java Web アプリケーションです。
- Apache Maven でビルドします。
- デフォルトのローカルデータベースは `db/hsqldb` の HSQLDB です。
- 起動後のアクセス先は以下です。

  http://localhost:8080/org.springframework.samples.jpetstore/

## 前提条件

- JDK 1.8 以上（`JAVA_HOME` は JDK を指すこと）
- Maven 2.x または 3.x
- Apache Tomcat 6.x 以上

## セットアップと起動手順

1. リポジトリをクローンします。

```bash
git clone https://github.com/a-makida/-AI_Migration_Training.git
cd jpetstore
```

2. プロジェクトをビルドします。

```bash
mvn clean package
```

3. ローカル JDBC 用の HSQLDB を起動します。

```bash
cd db/hsqldb
server.bat
```

4. 生成された WAR ファイルを Tomcat に配置します。

コピー先:

```text
target/org.springframework.samples.jpetstore-1.0.0-SNAPSHOT.war
```

Tomcat の `webapps` 配下に次の名前で配置します。

```text
<TOMCAT_HOME>/webapps/org.springframework.samples.jpetstore.war
```

5. Tomcat を起動し、ブラウザで以下を開きます。

```text
http://localhost:8080/org.springframework.samples.jpetstore/
```

## 補足

- Spring MVC 版を使いたい場合は、`src/main/webapp/WEB-INF/web.xml` の `*.do` マッピングを `action` ではなく `petstore` に切り替えます。
- 生成ファイルやローカル実行時の一時ファイルは Git に含めないようにしてください。
- Eclipse や IntelliJ などを使う場合は、Maven プロジェクトとしてインポートしてください。
