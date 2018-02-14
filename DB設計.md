# テーブル一覧
## 問題集テーブル questions
ID: id int pk/autoIncreament  
問題:　comment string    
答え: key int  
カテゴリ: category_id int foreign key(categories('id') 

## カテギリテーブル　categories
ID: id int pk/autoIncreament   
カテゴリ： category string  

## ユーザー結果テーブル　answers
ID： id int pk/autoIncreament  
ユーザーの答え: input_key int  
問題ID: question_id int foreign key  
カテゴリ: category_id int foreign key  
ユーザーID：user_id int foreign key  
## ユーザーテーブル users
ID: id int pk/autoIncreament  
ログインの名前: name string   
E-Mail： email string  unique()  
暗証番号: password string  
暗証番号を探す: rememberToken()  
作成時間:created_at timestamp  
更新時間:updated_at timestamp

 
 

 
