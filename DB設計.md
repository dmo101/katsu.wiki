# テーブル一覧
## 問題集テーブル questions
ID: id int pk/autoIncreament  
問題:　question varchar(255)   
答え: answer int  
選択肢1:section1 varchar(255)  
選択肢2:section2 varchar(255)  
選択肢3:section3 varchar(255)  
選択肢4:section4 varchar(255)    
カテゴリ: category_id int foreign key(categories('id')   
作成時間:created_at timestamp    
更新時間:updated_at timestamp  
ソフト削除:deleted_at  


## カテギリテーブル　categories
ID: id int pk/autoIncreament   
カテゴリ： category string  
親カテゴリ: parent_id int    
作成時間:created_at timestamp    
更新時間:updated_at timestamp  
ソフト削除:deleted_at  


## ユーザー結果テーブル　answers
ID： id int pk/autoIncreament  
ユーザーの答え: input_key int  
問題ID: question_id int foreign key  
カテゴリ: category_id int foreign key  
ユーザーID：user_id int foreign key  
作成時間:created_at timestamp   
更新時間:updated_at timestamp  
ソフト削除:deleted_at  

## ユーザーテーブル users
ID: id int pk/autoIncreament  
ログインの名前: name string   
E-Mail： email string  unique()  
暗証番号: password string  
暗証番号を探す: remember_token varchar(100)   
作成時間:created_at timestamp  
更新時間:updated_at timestamp    
ソフト削除:deleted_at

 
 

 
