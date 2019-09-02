### コンフィグファイル説明  
config|パラメータ|説明
:---:|:---:|:---
Debug|max / full / Default:normal / none|コンソールデバッグメッセージレベル
EventName|EventName|イベント名（管理用のフォルダ名となる）
Field|true|イベント範囲を指定する falseの場合サーバー全体となる
World|world|イベントを実施するワールド、Multiverse-Coreなどのマルチワールドにも対応
AreaPos1|200,50,100|起点（読込時、終点と比較され、最小値が設定される）
AreaPos2|100,2,200|終点
Difficulty||イベント難易度
　|Easy|ペナルティブロックは破壊できない＋警告
　|Normal|ペナルティブロックの警告メッセージのみ表示
　|Hard|ペナルティブロックの警告も無い（参加者の注意力が要求される）
UpperBlock||下層ブロックのみの掘削制限、ルール無視で鉱石のみを掘削する方が多い場合などに利用します
　|None|制限しない
　|Warning|注意喚起チャットメッセージ、採掘速度低下１０秒ペナルティ
　|Block|破壊不能、採掘速度低下１０秒のペナルティ発動
PlayerAlarm||プレイヤーのエリア所有権モード、他者エリア掘削の警告表示
　|true|警告する
　|false|警告しない
FreeBreak||参加者以外のブロック破壊を許すか/Free Block Break
　|true|全てのプレイヤーを許可 / All Player
　|false|イベント参加プレイヤーのみ / EntryPlayer Only
FreePlace||参加者以外のブロック設置を許すか/Allow block placement for non-participant
　|true|全プレイヤーを許可 / All Player
　|false|イベント参加プレイヤーのみ / Entry Player
SpecifiedPlace||登録ブロック以外の設置を許すか/Permit installation other than registration block
　|true|全て許可 / All Blocks
　|false|指定ブロックのみ / Event Block Only
ToolBreak|false|イベントツールのみ破壊可能とするか/Special Tools Only Break
ZeroPlace|false|ブロックのカウントがゼロの時、設置可能とするか/Block Count Zero Place
RePresent|2000|イベントアイテムを再配布するのに必要なスコアーコスト/Required score for redistributing gift Tool Items
UpdateCost|0|イベントツールのアップデートに必要なスコアーコスト/Score required for event tool update
CreativeCount|true|クリエイティブモードでのカウント停止/CreativeCount True = no Count False = Alwayes Count
Repair|0.1|ツールの耐久値警告設定（残り％）/Percentage of endurance value that can be updated ( 0.1 = 10% )
sendTitle|true|重要メッセージを画面中央に表示するか/Player.sendTitle Status
　||スコア達成アナウンス設定
ScoreNotice|10000|コンソールのみ（ゼロで無効）
ScoreBroadcast|100000|サーバーチャットアナウンス（ゼロで無効）
JOIN_MESSAGE|"§eイベントルールに則って参加してください [ §ahttps://bit.ly/2Tf7tL8§b ]"|イベント参加時にプレイヤーに表示されるメッセージ/Join Message
EventToolName|§bイベントツール|イベントツールの識別名称 / Event Tool Name
Present||イベントツールとして認識するItemリスト
Ex.|- IRON_PICKAXE|GOLDやDIAMONDでもOK
　|- IRON_SPADE|
　|- IRON_AXE|
BroadcastCommand||ScoreBroadcast達成時に実行されるコマンド一覧/When score set for broadcast, console command execution setting
Ex.|- discord broadcast %message%|
　|- give %player% BREAD 10|
###
  
# PointStone
イベントに置いて、破壊したブロックのポイントを設定します。  
  
・イベントに関するブロックのポイント設定/Count Stones  
・ポイントマイナス値はペナルティブロック扱い  
・ポイントゼロ値は足場ブロック扱い  
