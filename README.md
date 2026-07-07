# Spring JPetStore（Struts版）AI移行研修 実習用リポジトリ

このリポジトリは、Spring JPetStore サンプルアプリケーションの **Struts実装のみ** を抜き出した、AI駆動開発研修の実習用コピーです。
研修生は、このリポジトリのStruts実装を出発点として、AI（GitHub Copilot等）を使いSpring MVCへの移行に取り組みます。
実行に必要な手順をまとめ、環境依存ファイルをリポジトリに含めないように整理しています。

## 概要

- **Struts のみ**を含む Java Web アプリケーションです（Spring MVC実装は含まれていません。移行課題として自分で作成します）。
- ビジネスロジック層（Service/DAO）はSpringのDIコンテナ上で動作しており、画面層（Struts）だけを移行対象とすればよい構成になっています。
- Apache Maven でビルドします。
- デフォルトのローカルデータベースは `db/hsqldb` の HSQLDB です。
- 起動後のアクセス先は以下です。

  http://localhost:8080/org.springframework.samples.jpetstore/

## 前提条件

- JDK 1.8 以上（`JAVA_HOME` は JDK を指すこと）
- Maven 2.x または 3.x
- Apache Tomcat 6.x 以上（Eclipse上でTomcat v9.0の利用を推奨）

## セットアップと起動手順

1. リポジトリをクローンします。
```bash
git clone https://github.com/a-makida/AI_Migration_Training-B.git
cd AI_Migration_Training-B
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

4. EclipseでMavenプロジェクトとしてインポートし、Tomcatサーバーにプロジェクトを追加して起動します。
（コマンドラインで直接WARをTomcatの`webapps`配下に配置して起動することも可能です）

5. ブラウザで以下を開きます。
```text
http://localhost:8080/org.springframework.samples.jpetstore/
```
画面下部に「**(Currently running on the Struts web tier)**」と表示されれば起動成功です。

## このリポジトリでの研修課題

このアプリケーションのStruts実装（`src/main/java/.../web/struts`、`src/main/webapp/WEB-INF/jsp/struts`、`struts-config.xml`）を、AIを活用してSpring MVC実装へ移行してください。

- ビジネスロジック層（`dao`, `domain`, `service`）はStruts/Spring共通の資産のため、そのまま利用できます
- 移行後は`web.xml`に新しいDispatcherServletの定義・`servlet-mapping`を追加し、Struts用の定義と置き換える形になります

## 補足

- 生成ファイル（`target`など）やローカル実行時の一時ファイルは Git に含めないようにしてください。
- Eclipse や IntelliJ などを使う場合は、Maven プロジェクトとしてインポートしてください。
