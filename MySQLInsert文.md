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


-- 大見出しINSERT
insert into large_header (id, title) values (1,'震災後の行政手続き');
insert into large_header (id, title) values (2,'避難所での生活');
insert into large_header (id, title) values (3,'防災グッズ');
insert into large_header (id, title) values (4,'被災地ボランティア');
insert into large_header (id, title) values (5,'地震直後の動き');

-- 小見出しINSERT
insert into small_header (id, large_header_id, title)  values (1, 1, '身分証明');
insert into small_header (id, large_header_id, title)  values (2, 1, '住所');
insert into small_header (id, large_header_id, title)  values (3, 1, '税金・保険');
insert into small_header (id, large_header_id, title)  values (4, 2, '物資');
insert into small_header (id, large_header_id, title)  values (5, 2, '人間関係');
insert into small_header (id, large_header_id, title)  values (6, 2, '医療');
insert into small_header (id, large_header_id, title)  values (7, 3, '地震被害防止');
insert into small_header (id, large_header_id, title)  values (8, 3, '地震発生');
insert into small_header (id, large_header_id, title)  values (9, 3, '震災後');
insert into small_header (id, large_header_id, title)  values (10, 4, '支援物資');
insert into small_header (id, large_header_id, title)  values (11, 4, 'サービス');
insert into small_header (id, large_header_id, title)  values (12, 4, '募金');
insert into small_header (id, large_header_id, title)  values (13, 5, '避難経路');
insert into small_header (id, large_header_id, title)  values (14, 5, '二次災害の防止');
insert into small_header (id, large_header_id, title)  values (15, 5, '安否確認');


-- 大見出しタグINSERT
insert into large_header_tag (large_header_id, tag_id) values (1,1);
insert into large_header_tag (large_header_id, tag_id) values (1,2);
insert into large_header_tag (large_header_id, tag_id) values (1,3);
insert into large_header_tag (large_header_id, tag_id) values (1,4);
insert into large_header_tag (large_header_id, tag_id) values (2,5);
insert into large_header_tag (large_header_id, tag_id) values (2,6);
insert into large_header_tag (large_header_id, tag_id) values (2,7);
insert into large_header_tag (large_header_id, tag_id) values (2,9);
insert into large_header_tag (large_header_id, tag_id) values (3,6);
insert into large_header_tag (large_header_id, tag_id) values (3,7);
insert into large_header_tag (large_header_id, tag_id) values (3,8);
insert into large_header_tag (large_header_id, tag_id) values (3,9);
insert into large_header_tag (large_header_id, tag_id) values (4,7);
insert into large_header_tag (large_header_id, tag_id) values (4,6);
insert into large_header_tag (large_header_id, tag_id) values (4,1);
insert into large_header_tag (large_header_id, tag_id) values (4,5);
insert into large_header_tag (large_header_id, tag_id) values (5,5);
insert into large_header_tag (large_header_id, tag_id) values (5,7);
insert into large_header_tag (large_header_id, tag_id) values (5,9);
insert into large_header_tag (large_header_id, tag_id) values (5,6);


-- タグ
insert into tag (id, name) values (1, '手続');
insert into tag (id, name) values (2, '身分証明');
insert into tag (id, name) values (3, '保険');
insert into tag (id, name) values (4, '借金');
insert into tag (id, name) values (5, '衣服');
insert into tag (id, name) values (6, '食料');
insert into tag (id, name) values (7, 'アウトドア');
insert into tag (id, name) values (8, 'ライト');
insert into tag (id, name) values (9, '生活');                    

-- カード
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (1, 1, '携帯電話契約時の本人確認',
'震災により本人確認が困難な場合、携帯電話の契約に際して本人であることが難しくても携帯電話を契約できる。', 1, 32);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (2, 1, '身分証紛失時銀行での引き出し',
'本人確認証がない場合でも銀行の窓口で住所、指名、電話番号、預金残高で本人確認できます。しかし、この場合は、10万円までしか引き出せません。', 1, 12);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (3, 1, '緊急時においての身分証対策',
'地震発生時必ず身分証を携帯できるとは限りません。かといって非常持ち出しバッグのなかに常に免許証を入れておくこともできません。なので身分証のコピーを持ち出しバッグに入れておきましょう。', 1, 56);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (4, 1, '代理人による身分証明',
'代理人でも住民票を入手することができます。代理人に委任状を渡しておきましょう。', 1, 15);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (5, 2, '罹災証明書の申請',
'罹災証明書の発行するためには自治体に申請後自治体の調査員が現場の被害状況を調査し、被害程度を認定した後発行される。
自治体に申請する際、所有者や居住者の他に委任状をもった第三者でも申請できます。
被害程度の認定について不服がある場合自治体に申し出ることで再調査してもらえる場合があります。', 1, 49);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (6, 2, '宿泊施設の利用',
'地震発生時、宿泊施設を避難所として活用できる場合があります。ただし、高齢者や障がい者、妊婦などの避難所での生活において特別に配慮が必要な方とその介助者に限られます。', 1, 34);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (7, 2, '仮設住宅の申請',
'仮設住宅にはいるには申込書を窓口まで提出すればいいですが、鍵を受け取るには契約書と誓約書、罹災証明書が必要です。', 1, 9);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (8, 3, '地震保険について',
'地震保険では保険の対象である建物が全損、半損、一部損となったときに保険金が支払われます。
全損の場合、契約金額の100%。
半損の場合、契約金額の50%。
一部損の場合、契約金額の5%。', 1, 2);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (9, 3, '税金の減額',
'大きな地震の場合税金の優遇措置がとられます。
国税の所得税では、災害で住宅や家財などに損害が出た場合、確定申告することで所得税の全部また一部を軽減することができる。', 1, 72);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (10, 3, '借金について',
'地震により借金の返済が困難になった場合、特定調停手続、再生手続、破産手続を行うことができます。
特定調停手続とは当事者同士での話会いによる債務整理手続であり、簡易、迅速かつ柔軟な解決をはかることができます。
再生手続とは債務者の事業や経済生活の再生を図る手続きであり、借金等の返済を行いながら事業や経済生活を継続したい人に向いています。
破産手続きとは債務者の財産を金銭に変えて債権者に公平に分配する手続で、借金を無しにして再出発できます。', 1, 38);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (11, 4, '食料について',
'地震発生後、支援物資が届くまで何日かかれます。
備蓄食料は最低でも3日分は用意しておいた方がよいです。', 1, 23);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (12, 4, '物資が届くまで',
'国にの支援物資が届く目でのタイムラグは3~5日です。また運が良ければ風呂、洗濯の設備が設置されるかもしれません。', 1, 10);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (13, 4, '物資が届かない',
'避難所によっては支援物資が届かない、もしくは届いても全員分いきわたらない場合があります。
最悪避難所を移動したほうがよいかもしれません。', 1, 38);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (14, 5, '持ち物で強弱を作らない',
'避難所の中で資源を多く有している人もいますがこれは人間関係に強弱ができる原因になります。人間関係に強弱ができると集団の不和につながるので注意してください。', 1, 62);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (15, 5, '物資を見えるところに',
'避難所を運営する場合、何があって何がないのか周りに伝えるためみんなが見える所に物資を置いた方がよいです。', 1, 31);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (16, 5, 'ペットについて',
'ペットはほぼ間違いなく避難所に入れないでしょう。', 1, 61);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (17, 6, 'エコノミークラス症候群',
'狭い場所で手足を縮めているとエコノミークラス症候群になります。
車の中や避難所内で寝泊まりしていると起こりやすいので、長時間同じ姿勢を取らないようにしましょう。', 1, 65);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (18, 6, '感染症に注意',
'避難所では感染症が流行しやすくなります。不潔な水や土に触れない、おにぎりなどはラップで包んで作るなどで予防できます。', 1, 56);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (19, 6, '脱水症状',
'脱水症状には注意してください。脱水症状は必ずのどの渇きで現れるとは限りません。排尿の回数が減っているさいは注意して下さい。', 1, 30);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (20, 7, 'テレビの転倒防止',
'以外と忘れがちなテレビの転倒予防、最近のテレビには転倒対策ができるようになっているものが多いそうです。転倒対策は至極単純で家具とテレビをバンドで固定するだけです。
皆さんもやって見てください。', 1, 59);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (21, 7, '耐震マットの利用',
'皆さんは耐震マットを利用していますか？
耐震マットの多くは震度７の揺れに耐えるとうたわれています。
ただし、耐震マットには種類があり、耐震マットを設置する場所によって効果が弱くなってしまいます。
購入する際はしっかりと調べてから購入してください。', 1, 3);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (22, 7, '地震発生時ブレイカーを落としてくれるアイテム',
'地震が起こった際、ブレーカーを落とさなくてはなりません。しかし、地震によって停電が起こった場合ブレーカーを落とし忘れるかもしれません。最近では便利なものが売っていて地震発生時に自動でブレーカーを落とすグッズがあります。
仕組みは単純で地震の揺れを利用してブレーカーを落としているので電気を使用せず、取り付けも簡単です。', 1, 57);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (23, 7, '100円ショップ利用',
'100円ショップには地震発生時に役立つグッズがたくさん置いてあります。
100円ショップで帰るものを一覧にしておきます。
ばんそうこう
包帯
脱脂綿
懐中電灯
携帯ラジオ
携帯充電器
電池
マッチ
着火用ライター
ティッシュペーパー
ウェットティッシュ
圧縮袋
アルミシート
クリアケース
自転車用ロープ', 1, 45);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (24, 8, '優先して準備するもの',
'まず第一に準備するものは水と食料です。なぜなら地震発生後補給がくるまで自力で生き残らなければならないからです。水は一日3リットルを目安に準備しておくとよいでしょう。
非常食ですが賞味期限が長いものが理想的ですがポテトチップスやチョコレート、クッキーなどのカロリーの高いものでも良いです', 1, 19);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (25, 8, '懐中電灯に一工夫',
'暗闇の中ではライトの位置がわからなくなる場合があります。この時のためにライトに蛍光テープを貼っておくと暗闇の中でも位置を把握できる様になります。', 1, 8);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (26, 8, '避難時にあると便利なもの',
'避難時にあると快適に過ごせるものを紹介します
裁縫セット、ランプ、ランタン、カイロ、シート、ポリタンク、車輪付き旅行バッグ、台車、荷台付自転車、キャンプ用品などです。', 1, 28);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (27, 8, 'スリッパの準備を忘れずに',
'地震発生時、枕元にスリッパとライトを置いているかで生死を分ける場合があります。停電している時は真っ暗になり、なおかつ地震によって倒壊した家のガラスや釘が飛散していますこのような状況では明かりを持たず裸足で逃げるのは不可能に近いです。
また、家が倒壊して身動きが取れなくなった時のためにホイッスルも準備しておくと良いでしょう。', 1, 42);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (28, 9, 'アウトドアグッズ利用',
'地震発生時アウトドアグッズをもっているととても役に立ちます。
テントは簡単に組み立て可能なもので杭を打たなくてもよいものが望ましいです。
ランタンはLEDで連続点灯時間が長いものがよいです。
ヘッドライトは暗闇で動き回らなければならない場合、両手を使えるようになるのでとても便利です。
レインコートは雨の対策以外にも防寒にも使えます。
万能ツールはコンパクトでいろいろと使えます。', 1, 51);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (29, 9, '布粘着テープ活用術',
'布粘着テープは油性マジックを使ってメモに使用したり、ガラスの破片を取るために利用したりできる。', 1, 15);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (30, 9, 'ラップの使用法',
'ラップは食器の代わりに使えたり食料の保存に使えます。また、ケガの応急処置などにも使えるので避難する際に持っていくとよいでしょう。', 1, 12);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (31, 9, '液体ミルク',
'最近では粉ミルク以外にも液体ミルクがあり乳児に飲ませる手間が少ないため非常に便利である。', 1, 71);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (32, 10, '物資の配布',
'物資の配布を現地で行う際は必ず管理する人を立ててください。
管理者が不在の場合現地で混乱が予想されます。', 1, 52);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (33, 10, '食料を送る際',
'食料の賞味期限が長いものを選んでください。また、震災後期では非常食の他にもおいしい食べ物を送ってください。', 1, 13);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (34, 10, '第二の災害',
'第二の災害とは救援物資が被災地を襲うことを言います。
内容は送られてくる物資の消費ができなくなった、必要な物資が変わったなどで倉庫に物資がたまり倉庫を圧迫するなどです。', 1, 94);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (35, 11, '炊き出しについて',
'炊き出しを行う際は必ず材料を持参しましょう。
避難所の材料を絶対に使ってはなりません。', 1, 61);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (36, 11, 'プライバシーを守る',
'傾聴ボランティアなどで聞いた話などを別の人に話さないでください。許可なく活動報告としてまとめないでください。', 1, 18);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (37, 11, '支援をする前に',
'支援を行う前に何に困っているかなどを聞いても良いがその際には必ず何が得意か伝えるようにしましょう。
被災地では何もかもが不足しています。何ができるかを伝えると相手も仕事を割り振りやすくなります。', 1, 17);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (38, 12, '募金の行き先',
'募金を行う際は必ずどれくらい集まったか、どのように使われたのかどこかで必ず発表してください。', 1, 43);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (39, 12, 'どこかのだれか',
'街頭で募金活動を行う際は自分たちがどんな集団であるかわかりやすくしておいた方がよいです。', 1, 54);
insert into card (id, small_header_id, title,  content, create_user, thx_point)
values (40, 12, '募金する前に',
'街頭で募金するよりも赤十字に募金した方が確実に被災者を助けることにつながります。', 1, 46);


-- カードコンテンツ
insert into card_content (card_id, file_name,file_name_origin , file_type) values (
  22, 'switch.jpg', 'switch.jpg', 'image'
);
insert into card_content (card_id, file_name,file_name_origin , file_type) values (
  23, 'band.png', 'band.png', 'image'
);
insert into card_content (card_id, file_name,file_name_origin , file_type) values (
  23, 'light.jpg', 'light.jpg', 'image'
);
insert into card_content (card_id, file_name,file_name_origin , file_type) values (
  26, 'plastic-tank.jpg', 'plastic-tank.jpg', 'image'
);


-- ユーザ
-- insert into users (username, password,) values (1, 2);

-- request
insert into request (parent_request_id, large_header_id, small_header_id, title, comment, resolved, created) values (
    0, 1, 1, 'ペットの避難について', '犬を飼っているのですが、ペットを連れて避難してもよいのかが分からず不安です。ご存知の方はいらっしゃいますか？', 0, '2004/02/01'
);
insert into request (parent_request_id, large_header_id, small_header_id, title, comment, resolved,created) values (
    0, 1, 1, '水の確保の量について', '４人家族なのですが、どれだけの水を確保すれば大丈夫か知りたいです。', 0, '1998/02/01'
);

insert into request (parent_request_id, large_header_id, small_header_id, title, comment, resolved,created) values (
    0, 1, 1, '津波が来た時に逃げるべき高さについて', '海の近くに住んでいる者ですが、基本的にどれぐらいの高さの建物・土地に避難すればよいですか？', 0,'2016/02/01'
);

```