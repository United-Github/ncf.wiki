# 見本
``` sql
-- 大見出しINSERT
insert into large_header (id, title) values (1,'動物のケアについて');
insert into large_header (id, title) values (2,'家屋が倒壊した場合の対処');

-- 小見出しINSERT
insert into small_header (id, large_header_id, title)  values (1, 1, '猫');
insert into small_header (id, large_header_id, title)  values (2, 1, '犬');
insert into small_header (id, large_header_id, title)  values (3, 2, '撤去');
insert into small_header (id, large_header_id, title)  values (4, 2, '行政手続き');

-- 大見出しタグINSERT
insert into large_header_tag (large_header_id, tag_id) values (1,1);
insert into large_header_tag (large_header_id, tag_id) values (1,2);

-- タグ
insert into tag (id, name) values (1, '猫');
insert into tag (id, name) values (2, '犬');
insert into tag (id, name) values (3, 'タコ');

-- カード
insert into card (small_header_id, title,  content, create_user, thx_point) 
values (1, '地震発生時、猫がびっくりしたときの対処法', 
'取りあえず、揺らしとけ。あいつらバカだから勝手に勘違いする', 1, 32); 
insert into card (small_header_id, title,  content, create_user, thx_point) 
values (1, '備えておくとよい猫のペット用具', 
'銀の皿, モンプチ、トイレの砂でも用意しとけえええええええええ', 1, 12); 
insert into card (small_header_id, title,  content, create_user, thx_point) 
values (1, '猫を避難所に連れて行けない時の対処法', 
'無理だああああああああああああああ！！あきらめろ！！！！！！！！！！', 1, 32);

insert into card (small_header_id, title,  content, create_user, thx_point)  
values (3, '費用について', 
'撤去は時間がかかるぞおおおおおおお', 1, 12); 

insert into card (small_header_id, title,  content, create_user, thx_point) 
values (4, '半壊の場合', 
'頑張れ', 1, 12); 

-- カードコンテンツ
insert into card_content (card_id, file_name,file_name_origin , file_type) values (
  1, 'iroiro.png', 'aaa.png', 'image'  
);
insert into card_content (card_id, file_name,file_name_origin , file_type) values (
  1, 'owawa.png', 'aaa.png', 'image'  
);

-- ユーザ 
-- insert into users (username, password,) values (1, 2);

-- request
insert into request (parent_request_id, large_header_id, small_header_id, title, comment, resolved, created) values (
    0, 1, 1, 'DNSってなんですか？', 'DNSサーバです', 0, '2004/02/01'
);
insert into request (parent_request_id, large_header_id, small_header_id, title, comment, resolved,created) values (
    0, 1, 1, '好きな食べ物は？', '麻婆豆腐', 0, '1998/02/01'
);

insert into request (parent_request_id, large_header_id, small_header_id, title, comment, resolved,created) values (
    0, 1, 1, 'あああ', 'ほほほ', 0,'2016/02/01'
);



```

# データはここに書いて
``` sql
```