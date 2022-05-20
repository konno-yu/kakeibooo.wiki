## `Supabase`を活用した開発方法

Kakeiboooではバックエンドとデータベースに[`Supabase`](https://supabase.com/)を利用しています。<br/>
これによってクライアントサイドの開発に集中できるようにしています。

開発を進めるにあたり、`Supabase`のデータベースに格納されたデータを扱うことになりますが、<br/>
大きく分けて

1. **デプロイされたデータベースにアクセスして開発を進めるケース**
2. **ローカルにデータベースを立てて開発を進めるケース**

の2パターンがあります。


### **共通で必要となる準備**

* `Supabase`のアカウントは作成しておいてください
* `Supabase`への接続情報を記録する`.env`ファイルも作成しておいてください
* `npm install -g supabase`を叩いておいてください


### **1.デプロイされたデータベースにアクセスして開発を進めるケース**

テーブルの新規作成や既存テーブルの定義変更はせず、すでにあるデータを使ってUIを構築する場合はこちらでよいと思います。<br/>
`Supabase`のアカウントを作成したら、`Supabase`内にあるKakeiboooプロジェクトの参照権限をもらってください。

参照権限が付与されたら、`.env`ファイルに以下2行を追記します。

```
SUPABASE_URL=https://[APP_KEY].supabase.co
SUPABASE_ANON_KEY=[APP_ANON_KEY]
```

この状態で `npm run client` を実行すると、クライアントはローカル、データベースはデプロイ先の状態で開発を進めることができます。<br/>
⚠️ **注意**：**`Supabase`の無料枠ではデータベースが500MBまでしか利用できないので不要なデータは作成しないようにしてください。**


### **2. ローカルにデータベースを立てて開発を進めるケース**

`supabase start` を叩くとローカルで`Supabase`が起動します（Docker環境）。<br/>
**※初回実行時は`supabase init` が必要かもしれません**

`Supabase`が起動すると、

```
API URL: http://localhost:54321
DB URL: postgresql://postgres:postgres@localhost:54322/postgres
Studio URL: http://localhost:54323
anon key: xxxxxxxxxxxxxxxxxxxxx
service_role key: yyyyyyyyyyyyyyyyyyy
```

のような情報が表示されるので、`API_URL`と`anon key`を`.env`ファイルに記載しておきます。

```
SUPABASE_URL=http://localhost:54321
SUPABASE_ANON_KEY=xxxxxxxxxxxxxxxxxxxxxxxx
```

この状態で `npm run client` を叩くとクライアントもデータベースもローカルの状態で開発を進めることができます。<br/>
基本的にはこちらの方法で開発を進めてください。


### テーブルの作成およびデータベースのマイグレーション

ローカルで`Supabase`を起動すると、`supabase/migrations`に含まれるSQLファイルを元にデータベースやテーブルが作成されます。<br/>
新たにテーブルを作成したときやテーブル定義を変更したときには都度マイグレーションファイルを作成することになります。<br/>

#### **1. リモートとローカルをリンクする**
ローカルの変更をリモートに変更するため、以下のコマンドを叩いてリモートデータベースの情報を登録します。<br/>
`DB_PASSWORD`と`PROJECT_REF`は管理者に聞いてください。

```
 $ supabase db remote set postgres://postgres:<YOUR_DB_PASSWORD>@db.<YOUR_PROJECT_REF>.supabase.co:6543/postgres
```

#### **2. データベースを編集する**

ローカル環境の場合、`localhost:54323`にアクセスすると`Supabase`のダッシュボードが開くので、<br/>
そこでデータテーブルの作成や定義変更をGUIから実施することができます。

#### **3. マイグレーションファイルの作成 + 変更のプッシュ**

ローカルの変更をマイグレーションファイルにするためには `supabase db commit ${マイグレーションファイル名}`を叩きます。<br/>
実行が完了すると`supabase/migrations`下にファイルが作成されます。

続けて、この変更をリモートのデータベース（=`vercel`にデプロイしたアプリケーションが指すデータベース）にも反映するために `supabase db push`を叩きます。<br/>
これでデータベースの編集〜リモートへの反映までが完了です。<br/>
マイグレーションファイルは忘れずにコミットするようにしてください。<br/>
⚠️ **注意**：**この手順はまだ運用実績がないのでしっかり確認が必要です。**
