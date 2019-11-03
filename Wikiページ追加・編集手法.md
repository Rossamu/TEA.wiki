# Wikiページの形式

基本的にはmarkdown形式で作成するものとします。



# Wikiページの追加

Wikiから直接、[New Page]をボタンを押下してページを追加します。

![コメント 2019-11-03 201023](https://user-images.githubusercontent.com/10665134/68084215-0f6e6580-fe76-11e9-874a-9ba81e51731c.png)



または、以下の画像にあるURLからwiki自体をcloneし、リポジトリ内に*.mdのファイルを作成し、それをpushしてください。

![コメント 2019-11-03 202103](https://user-images.githubusercontent.com/10665134/68084315-7d675c80-fe77-11e9-8f49-f653d5d84875.png)



# Wikiのページ編集

## ページ内容の編集

直接ブラウザから編集を行うか、cloneしてきたリポジトリ内のファイルをmarkdown形式で編集してpushを行ってください。



## ページに画像を追加する

（少し裏技的になってしまいますが、今回のプロジェクトだと以下の方法を採用します）



1. まずアップロードしたい画像をローカルに用意するか、クリップボード上に残しておきます。

2. プロジェクトのGithubページを開いて、"Issues"タブを開きます。
   ![image](https://user-images.githubusercontent.com/10665134/68084666-fec0ee00-fe7b-11e9-8aa8-cddb6b427ad8.png)

3. "New issue"を押下してください。

   ![image](https://user-images.githubusercontent.com/10665134/68084690-48a9d400-fe7c-11e9-80bb-9acee9d38182.png)

   開いたIssuesでの"Write"部分に画像をD&D、もしくはクリップボードから貼り付け(Ctrl + V)をすることで画像をアップロードできます。画像を使用する場合にはアップロード後のリンクをページ編集時に挿入してください。

   ![image](https://user-images.githubusercontent.com/10665134/68084721-e2718100-fe7c-11e9-82b7-fcada40f8d10.png)

4. ただし作成したIssueはSubmitを行わないでください！



# Sidebarへのページ追加方法

ブラウザ又は、cloneしたリポジトリ内の"_Sidebar.md"から編集することができます。



ブラウザ上からの場合は、サイドバーの編集マークを押下してからWriteページを開いてください。
![image](https://user-images.githubusercontent.com/10665134/68087756-df39bd80-fe9b-11e9-93e3-6db3d631d413.png)



Writeページ、又は"_Sidebar.md"を開いたら、[[home]]の下にインデント+[[ページ名]]があると思いますが、同様の記述でここに追加したいページ名を記載することでサイドバーにも表示されるようになります。リポジトリ内から行った場合はpushを忘れないでください。

