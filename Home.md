* # MD記法の練習用

# tpNpcChat
すぐに消えてしまうテキストをログに残すアドオンです。  
主に「NPCの台詞」がチャットにログとして残るようになります。  

クエストなどでNPCの話がログに残らないのが気になったので作成しました。  
後から読み返すことが可能になります。  

1.1.0より、システムからの通知(NOTICE)の一部が表示されるようになっています。

| アイコン | 利用ケース | ToS内部の名前 | 設定の名前 |
| ---- | ---- | ---- | ---- |
| △に！ | クエストやダンジョンのメッセージ<br>115IDや240IDの開通がログに残ります | NOTICE_Dm_! | isShowExc |
| 巻物 | 防衛戦のメッセージなど<br>防衛戦で取得アイテムがログに残ります | NOTICE_Dm_scroll | isShowScr |
| 旗 | IDでボスの出現など | NOTICE_Dm_Clear | isShowClr |
| 宝石 | 特定アイテムの入手 | NOTICE_Dm_GetItem | isShowGet |
| 頭部 | キャラレベルアップ | NOTICE_Dm_levelup_base | isShowLvl |
| 交差剣 | クラスレベルアップ | NOTICE_Dm_levelup_skill | isShowLvl |


設定が増えてログが多くなっているため、ON/OFFが可能になっています。
「/addons/tpnpcchat/settings.json」をテキストで編集して、上記表の「設定の名前」項目をfalseにすると表示されなくなります。


|名前|説明|
|---|---|
| tpNpcChat | すぐに消えてしまうテキストをログに残すアドオンです。<br>主に「NPCの台詞」がチャットにログとして残るようになります。 |

## ライセンス
このリポジトリにおける全ソース・リリースに対する、  
一部または全部の使用(組み込み)・改変・頒布を、  
一切の表記なし・確認なしで利用することが出来ます。  
(ないとは思いますが、商用も可です)  

要は自由です。  


# tpFarmed
手に入れた物に関するログが出ます。  
v1.0.0でダメージ集計に対応しました。  
v1.2.0でチャンネル切り替え機能を追加しました。


- マップ切り替え時に前マップの取得経験とシルバー表示(無い物は出ません)
- アイテム取得時に個数と総個数を表示  
  重ならないものは個数が出ません
- アイテム取得時に冒険日誌の進捗表示  
  カウントは疑似カウントです、本来カウントされない取得方法でも加算表示されます
- ダメージ集計は対応するログの設定がONでないと集計されません  
  ログの設定はキャラ毎なので注意


設定あります。  
「/addons/tpfarmed/stg_tpfarmed.json」をテキストで編集してください。

| 名称 | 効果 |
| ---- | ---- |
| isShowCube	 | true/false　falseだとキューブ開封時の専用ログが出なくなります。	 |
| isShowSilver	 | true/false　falseだとシルバー取得時のログが出なくなります。	 |
| isShowJournal	 | true/false　falseだと冒険日誌用のカウントが出なくなります。	 |
| isShowGiveDmg	 | true/false　falseだと与ダメージ集計ログが出なくなります。	 |
| isShowTakeDmg	 | true/false　falseだと受ダメージ集計ログが出なくなります。	 |
| isShowExpGain	 | true/false　falseだと10分ごとの経験集計ログが出なくなります。	 |
| isShowPopCnt	 | true/false　falseだとCh人数変動時のログが出なくなります。	 |
| isShowTimeTbl	 | true/false　falseだと10分ごとのログが全て出なくなります。	 |
| ManyMoney		 | true/false　この価格を超えると、上記がfalseでも表示されます。	 |
| useUI		 | true/false　falseだと表示ウィンドウが出なくなります。	 |
| useUIExp	 | true/false　falseだと表示ウィンドウから経験値がなくなりコンパクトになります。	 |
| useUIChCh	 | true/false　falseだと表示ウィンドウのチャンネルチェンジャーは表示されなくなります。	 |






