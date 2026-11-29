# syokugyoudice
職業ダイス
<meta charset="utf-8">
<title>CoC職業ダイス 共有版</title>
<meta name="claude:viewport-fit-sides" content="cover">
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
:root{
  --bg:#f4efe6; --panel:#fffdf8; --ink:#2a2420; --sub:#6f655c; --line:#d9cfc2;
  --accent:#7a2e2e; --accent-ink:#fff; --die:#2a2420; --die-ink:#f4efe6; --warn:#a15c00;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#16130f; --panel:#221d18; --ink:#ece4d8; --sub:#a89c8e; --line:#3b332b;
    --accent:#c0564f; --accent-ink:#fff; --die:#ece4d8; --die-ink:#16130f; --warn:#e0a040; color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#16130f; --panel:#221d18; --ink:#ece4d8; --sub:#a89c8e; --line:#3b332b;
  --accent:#c0564f; --accent-ink:#fff; --die:#ece4d8; --die-ink:#16130f; --warn:#e0a040; color-scheme:dark;
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Yu Gothic UI","Hiragino Sans","Meiryo",sans-serif;line-height:1.6}
.wrap{max-width:960px;margin:0 auto;padding-block:16px;padding-left:max(16px, env(safe-area-inset-left, 0px));padding-right:max(16px, env(safe-area-inset-right, 0px))}
button:focus-visible,input:focus-visible,textarea:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
header{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:12px;margin-bottom:12px}
h1{font-size:1.4rem;margin:0;letter-spacing:.05em}
.seg{display:inline-flex;border:1px solid var(--line);border-radius:8px;overflow:hidden}
.seg button{border:0;background:var(--panel);color:var(--ink);padding:6px 14px;cursor:pointer;font:inherit}
.seg button.on{background:var(--accent);color:var(--accent-ink)}
nav.tabs{display:flex;gap:4px;border-bottom:1px solid var(--line);margin-bottom:16px;flex-wrap:wrap}
nav.tabs button{border:0;background:none;color:var(--sub);padding:8px 14px;cursor:pointer;font:inherit;border-bottom:3px solid transparent}
nav.tabs button.on{color:var(--ink);border-bottom-color:var(--accent);font-weight:bold}
.panel{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:16px;margin-bottom:16px}
.dice{display:flex;gap:16px;flex-wrap:wrap;align-items:center;justify-content:center;margin:8px 0 16px}
.die{width:96px;height:96px;border-radius:16px;background:var(--die);color:var(--die-ink);display:flex;flex-direction:column;align-items:center;justify-content:center}
.die b{font-size:2.4rem;line-height:1}
.die small{font-size:.75rem;opacity:.8}
.btns{display:flex;gap:8px;flex-wrap:wrap;justify-content:center}
button.act{border:1px solid var(--accent);background:var(--accent);color:var(--accent-ink);padding:8px 16px;border-radius:8px;cursor:pointer;font:inherit}
button.ghost{border:1px solid var(--line);background:var(--panel);color:var(--ink);padding:8px 16px;border-radius:8px;cursor:pointer;font:inherit}
button:disabled{opacity:.4;cursor:default}
.manual{display:flex;gap:8px;align-items:center;justify-content:center;flex-wrap:wrap;margin-top:12px;color:var(--sub);font-size:.9rem}
input,textarea{font:inherit;color:var(--ink);background:var(--bg);border:1px solid var(--line);border-radius:6px;padding:6px 8px}
.manual input{width:64px;text-align:center}
.result .step{color:var(--sub);font-size:.9rem}
.result h2{font-size:1.6rem;margin:4px 0}
.result .desc{margin:0 0 12px;padding:8px 12px;border-left:3px solid var(--accent);background:var(--bg);border-radius:4px}
.result .desc::before{content:"どんな仕事？";display:block;font-size:.8rem;color:var(--sub)}
.result .desc:empty{display:none}
.occ{border-top:1px dashed var(--line);padding-top:12px}
.occ h3{margin:0 0 8px;font-size:1.15rem}
.occ dl{margin:0;display:grid;grid-template-columns:max-content 1fr;gap:4px 12px}
.occ dt{color:var(--sub)}
.occ dd{margin:0;white-space:pre-wrap}
.skills{display:flex;flex-wrap:wrap;gap:6px}
.skills span{border:1px solid var(--line);border-radius:999px;padding:2px 10px;font-size:.9rem}
.warn{color:var(--warn)}
.history{font-size:.9rem;color:var(--sub);padding-left:1.2em;margin:0}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:12px}
.card{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:12px}
.card label{display:block;font-size:.85rem;color:var(--sub);margin-top:8px}
.card input,.card textarea{width:100%}
.card textarea{min-height:72px;resize:vertical}
.card .jobs{font-size:.8rem;color:var(--sub);margin-top:6px}
.card.filled{border-color:var(--accent)}
.tbl h3{margin:0 0 6px;font-size:1rem}
.tbl ol{margin:0;padding-left:2em;font-size:.9rem}
.tbl li span{color:var(--sub)}
.note{font-size:.9rem;color:var(--sub)}
.hidden{display:none !important}
.toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:8px 16px;border-radius:8px;opacity:0;transition:opacity .2s;pointer-events:none}
.toast.show{opacity:1}
</style>
<div class="wrap">
  <header>
    <h1>CoC職業ダイス</h1>
  </header>

  <nav class="tabs">
    <button data-tab="dice" class="on">ダイスを振る</button>
    <button data-tab="input">職業技能の入力</button>
    <button data-tab="table">ダイス表一覧</button>
  </nav>

  <!-- ダイス -->
  <section id="tab-dice">
    <div class="panel">
      <div class="dice">
        <div class="die"><small>分野 1D10</small><b id="d1">-</b></div>
        <div class="die"><small>職業 1D50</small><b id="d2">-</b></div>
      </div>
      <div class="btns">
        <button class="act" id="roll1">① 1D10 で分野を決める</button>
        <button class="act" id="roll2" disabled>② 1D50 で職業を決める</button>
        <button class="ghost" id="rollAll">まとめて振る</button>
      </div>
      <div class="manual">
        ココフォリアで振った出目を入れる：
        分野 <input id="m1" type="number" min="1" max="10">
        職業 <input id="m2" type="number" min="1" max="50">
        <button class="ghost" id="mGo">表示</button>
      </div>
    </div>

    <div class="panel" id="wishPanel">
      <strong>取得したい技能から振る</strong>
      <p class="note" style="margin:4px 0 8px">技能を最大3つ入れると、その技能が職業技能に含まれる職業だけを候補にしてダイスを振ります（「職業技能の入力」タブで入力した内容から探します）。</p>
      <div class="manual" style="justify-content:flex-start;margin-top:0">
        <input id="w1" list="skillList" placeholder="技能1" style="width:120px;text-align:left">
        <input id="w2" list="skillList" placeholder="技能2" style="width:120px;text-align:left">
        <input id="w3" list="skillList" placeholder="技能3" style="width:120px;text-align:left">
        <datalist id="skillList"></datalist>
        <label><input type="radio" name="wmode" value="all" checked> すべて含む</label>
        <label><input type="radio" name="wmode" value="any"> どれか含む</label>
      </div>
      <div class="btns" style="justify-content:flex-start;margin-top:8px;align-items:center">
        <button class="act" id="wRoll" disabled>候補から振る</button>
        <span class="note" id="wInfo"></span>
      </div>
    </div>

    <div class="panel result hidden" id="result">
      <div class="step" id="rStep"></div>
      <h2 id="rJob"></h2>
      <p class="desc" id="rDesc"></p>
      <div class="occ" id="rOcc"></div>
      <div class="btns" style="margin-top:12px">
        <button class="ghost" id="copy">結果をコピー</button>
        <button class="ghost" id="toInput">この公式職業の技能を入力する</button>
      </div>
    </div>

    <div class="panel">
      <div class="btns" style="justify-content:space-between;align-items:center">
        <strong>履歴</strong>
        <button class="ghost" id="copyPalette">ココフォリア用チャットパレットをコピー</button>
      </div>
      <ol class="history" id="history"></ol>
    </div>
  </section>

  <!-- 入力 -->
  <section id="tab-input" class="hidden">
    <div class="panel note">
      公式職業ごとの<strong>職業技能</strong>は最初から入っています。直したいところだけ書き換えてください（書き換えた内容はこのブラウザに保存されます）。<br>
      ・職業名を別の呼び方で表示したいときだけ、「表示する職業名」を書き換えてください。<br>
      ・職業技能は「、」で区切ると、結果画面でひとつずつ表示されます。「＋次の技能から１つ選択：〇〇、〇〇」のような選択式は、改行して「＋」から始まる行に書いてください。<br>
      ・入力内容はこのブラウザだけに自動保存されます（ほかの人には見えません）。別のPCで使うときや念のためのバックアップには、「バックアップをコピー」でコピーした文字をメモ帳などに保存し、「バックアップを貼り付けて復元」で戻してください。
      <div class="btns" style="justify-content:flex-start;margin-top:8px">
        <button class="act" id="fileBtn">ファイルから読み込む</button>
        <input type="file" id="fileIn" accept=".json,application/json,text/plain" class="hidden">
        <button class="ghost" id="export">バックアップをコピー</button>
        <button class="ghost" id="importBtn">バックアップを貼り付けて復元</button>
      </div>
      <div id="importBox" class="hidden" style="margin-top:8px">
        <textarea id="importText" style="width:100%;min-height:96px" placeholder="コピーしておいたバックアップをここに貼り付けてください"></textarea>
        <div class="btns" style="justify-content:flex-start;margin-top:6px">
          <button class="act" id="importGo">復元する</button>
        </div>
      </div>
    </div>
    <div class="grid" id="inputGrid"></div>
  </section>

  <!-- 一覧 -->
  <section id="tab-table" class="hidden">
    <div class="grid tbl" id="tableGrid"></div>
  </section>
</div>
<div class="toast" id="toast"></div>

<script>
// ===== 公式職業の分類（名前はルールブックに合わせて入力画面で変更可） =====
const LABELS = {
  doc:'医師', nurse:'看護師', police:'警察官', det:'刑事', pi:'私立探偵', law:'弁護士',
  mil:'軍人', fire:'消防士', prof:'大学教授', sci:'科学者', anti:'古物研究家', lib:'図書館員',
  writer:'作家', journ:'記者', photo:'写真家', artist:'芸術家', ent:'エンターテイナー',
  music:'ミュージシャン', athlete:'スポーツ選手', cleric:'聖職者', occult:'オカルティスト',
  eng:'技術者', it:'プログラマー', craft:'職人', driver:'ドライバー', pilot:'パイロット',
  sailor:'船員', farm:'農林業従事者', hunter:'ハンター', animal:'動物使い', explorer:'探検家',
  cook:'料理人', biz:'ビジネスマン', sales:'セールスマン', crim:'犯罪者', dil:'ディレッタント'
};

// ===== ダイス表：1D10 分野 × 1D20 職業 [職業名, 公式職業の分類, 説明] =====
const CATS = [
 {name:'医療・福祉', jobs:[
  ['外科医','doc','手術を執刀する医師'],['救急救命士','nurse','救急車で駆けつけ現場で処置する'],
  ['看護師','nurse','病棟で患者を支える'],['薬剤師','doc','薬の調合と管理のプロ'],
  ['法医学者','doc','遺体から死因を突き止める'],['精神科医','doc','心の病を診る医師'],
  ['獣医師','doc','動物を診る医師'],['臨床心理士','doc','カウンセリングで心を支える'],
  ['助産師','nurse','出産に立ち会う'],['ボーンセッター','nurse','手技だけで骨を接ぐ伝統の接骨師'],
  ['ヒル療法士','nurse','ヒルに血を吸わせて治療する'],['法医昆虫学者','sci','遺体に湧く虫から死亡時期を割り出す'],
  ['漢方医','doc','生薬で治療する東洋医'],['エンバーマー','doc','遺体を生前の姿に整える遺体衛生保全士'],
  ['呪医（ウィッチドクター）','occult','アフリカなどの伝統的な治療者'],['臓器移植コーディネーター','nurse','提供者と患者をつなぐ'],
  ['サナトリウム職員','nurse','人里離れた療養所で働く'],['盲導犬訓練士','animal','盲導犬を育てる'],
  ['アロマセラピスト','craft','香りで心身を癒やす'],['治験ボランティア','dil','新薬を試す被験者']]},
 {name:'公務・治安', jobs:[
  ['交番の巡査','police','街の平和を守るお巡りさん'],['刑事','det','事件を捜査する'],
  ['鑑識官','det','指紋や証拠を分析する'],['麻薬取締官','det','薬物犯罪を追う'],
  ['消防士','fire','火災や災害の現場に飛び込む'],['自衛官','mil','国防と災害派遣を担う'],
  ['海上保安官','sailor','海の警察・消防'],['騎馬警官','police','馬に乗って街を巡回する'],
  ['税関職員','police','密輸品を水際で止める'],['外交官','law','国を代表して交渉する'],
  ['裁判官','law','法廷で判決を下す'],['検察官','law','被疑者を起訴する'],
  ['公安調査官','pi','国内の諜報活動を担う'],['SP（要人警護）','police','要人を身を挺して守る'],
  ['爆発物処理班','mil','爆弾を解体する'],['ロイヤルガード','mil','熊毛帽で英国王宮を守る近衛兵'],
  ['スイス衛兵','mil','バチカンを守る伝統の衛兵'],['森林警備隊員（レンジャー）','hunter','国立公園の自然と人を守る'],
  ['灯台守','sailor','孤島で灯りを守り続ける'],['王室の白鳥調査官','animal','英国テムズ川の白鳥を数えて記録する']]},
 {name:'学術・研究', jobs:[
  ['考古学者','anti','遺跡を発掘する'],['民俗学者','prof','伝承や風習を調べる'],
  ['天文学者','sci','星空の謎を追う'],['物理学者','sci','宇宙の法則を探る'],
  ['生物学者','sci','生き物の仕組みを研究する'],['言語学者','prof','言葉の成り立ちを探る'],
  ['歴史学者','prof','史料から過去を読み解く'],['博物館の学芸員','anti','収蔵品を研究し展示する'],
  ['古書店主','anti','古い本に囲まれて暮らす'],['図書館司書','lib','本と情報の案内人'],
  ['文書修復家','craft','傷んだ古文書を蘇らせる'],['ミイラ研究者','anti','ミイラを調べて古代を知る'],
  ['火山学者','sci','火口に近づく研究者'],['深海生物研究者','sci','暗い海の底の生物を追う'],
  ['暗号解読者','sci','暗号を解き明かす'],['南極観測隊員','explorer','極寒の地で観測を続ける'],
  ['UFO研究家','occult','未確認飛行物体を追う'],['未確認生物学者','occult','ネッシーや雪男を追うクリプトゾロジスト'],
  ['大学院生','prof','研究に明け暮れる学生'],['隕石ハンター','explorer','砂漠や氷原で隕石を探し売る']]},
 {name:'芸術・芸能', jobs:[
  ['画家','artist','キャンバスに世界を描く'],['彫刻家','artist','石や木から形を掘り出す'],
  ['小説家','writer','物語を紡ぐ'],['漫画家','artist','コマで物語を描く'],
  ['影絵芝居師','ent','インドネシアのワヤンなど影で物語を演じる'],['声優','ent','声で命を吹き込む'],
  ['ヨーデル歌手','music','アルプスの裏声唱法で歌う'],['ピアニスト','music','鍵盤を操る'],
  ['マジシャン','ent','不思議を演出する'],['腹話術師','ent','人形と掛け合う'],
  ['落語家','ent','一人で何役も演じる噺家'],['能楽師','ent','能面をつけて舞う'],
  ['サーカス団員','athlete','空中ブランコや綱渡りを演じる'],['映画監督','ent','映像作品を指揮する'],
  ['特殊メイクアーティスト','artist','傷や怪物を作り出す'],['ベリーダンサー','ent','中東発祥の舞踊を踊る'],
  ['ホーミー歌手','music','モンゴルの喉歌で二つの音を出す'],['路上パフォーマー','ent','街角で投げ銭を集める'],
  ['人形師','craft','人形を作り、操る'],['調香師','artist','香水を創る']]},
 {name:'報道・メディア・ネット', jobs:[
  ['新聞記者','journ','事件を取材して書く'],['戦場カメラマン','photo','紛争地を撮る'],
  ['雑誌編集者','writer','誌面を企画し作る'],['テレビディレクター','journ','番組を作る'],
  ['競馬実況アナウンサー','ent','早口でレースを実況する'],['ラジオDJ','ent','声と音楽で番組を回す'],
  ['フリーライター','writer','依頼された記事を書く'],['動画配信者','ent','動画で生計を立てる'],
  ['VTuber','ent','アバターで配信する'],['ゲーム実況者','ent','ゲームを遊んで見せる'],
  ['ASMR配信者','ent','ささやき声や咀嚼音を届ける'],['パパラッチ','photo','有名人を追い回して撮る'],
  ['オカルト雑誌記者','journ','怪奇現象を取材する'],['心霊スポット配信者','journ','曰く付きの場所から生配信する'],
  ['ドキュメンタリー作家','journ','現実を映像に記録する'],['翻訳家','writer','言葉の橋渡しをする'],
  ['写真家','photo','一瞬を切り取る'],['インフルエンサー','ent','SNSで流行を作る'],
  ['ゴーストライター','writer','他人の名で本を書く'],['ストームチェイサー','photo','竜巻を追って撮影する']]},
 {name:'商業・サービス', jobs:[
  ['行列並び代行','dil','人気店の行列に代わりに並ぶ'],['営業マン','sales','足で稼ぐ'],
  ['レンタル家族','ent','依頼人の家族や恋人を演じる'],['アイスホテルの従業員','biz','氷でできたホテルで客をもてなす'],
  ['バーテンダー','cook','カクテルと会話を提供する'],['シェフ','cook','厨房を仕切る'],
  ['寿司職人','cook','握りで勝負する'],['ソムリエ','cook','ワインを選ぶ'],
  ['美容師','craft','髪を整える'],['葬儀屋','biz','故人を送り出す'],
  ['骨董商','anti','古美術品を売買する'],['質屋','sales','品物を担保にお金を貸す'],
  ['古着バイヤー','sales','世界中から古着を仕入れる'],['コンシェルジュ','biz','客のどんな頼みにも応える'],
  ['ツアーガイド','explorer','旅行者を案内する'],['執事','biz','屋敷の主に仕える'],
  ['占い師','occult','運命を読む'],['プロの添い寝屋','ent','添い寝で安らぎを提供する'],
  ['ゴンドリエーレ','sailor','ヴェネツィアのゴンドラ漕ぎ'],['結婚式の代理出席人','ent','友人役として式に出る']]},
 {name:'技術・工業・IT', jobs:[
  ['プログラマー','it','コードを書く'],['ホワイトハッカー','it','攻撃からシステムを守る'],
  ['ジェットコースター点検員','eng','毎朝レールを歩いて点検する'],['花火師','craft','夜空に大輪を咲かせる'],
  ['からくり人形師','craft','歯車仕掛けの人形を作る'],['時計職人','craft','精密な歯車を組む'],
  ['鍛冶職人','craft','鉄を打つ'],['宮大工','craft','寺社を建て直す'],
  ['鍵師','craft','どんな鍵でも開ける'],['建築家','eng','建物を設計する'],
  ['鉄道運転士','driver','列車を走らせる'],['タクシー運転手','driver','街を知り尽くす'],
  ['長距離トラック運転手','driver','夜通し荷を運ぶ'],['旅客機パイロット','pilot','空の旅を担う'],
  ['ドローン操縦士','pilot','空から撮影・点検する'],['潜水士','sailor','水中で作業する'],
  ['鳶職','craft','高所で足場を組む'],['ゲーム開発者','it','ゲームを作る'],
  ['ロボット工学者','sci','ロボットを設計する'],['ピアノ調律師','craft','音を整える']]},
 {name:'農林水産・自然', jobs:[
  ['農家','farm','作物を育てる'],['伝書鳩の飼育家','animal','鳩を育てて手紙を運ばせる'],
  ['漁師','sailor','海に出て魚を獲る'],['マタギ','hunter','山で獣を狩る伝統の猟師'],
  ['ペンギンの数え係','sci','南極でペンギンの個体数を数える'],['養蜂家','farm','ミツバチと暮らす'],
  ['鷹匠','animal','鷹を操る'],['山岳ガイド','explorer','登山者を山頂へ導く'],
  ['動物園の飼育員','animal','動物の世話をする'],['トリュフハンター','farm','犬や豚とトリュフを探す'],
  ['ひよこ鑑定士','farm','ひよこのオスメスを見分ける'],['羊飼い','animal','羊の群れを率いる'],
  ['ワイン醸造家','farm','ブドウからワインを造る'],['ラクダの隊商','explorer','ラクダを連れて砂漠を渡る'],
  ['真珠養殖家','farm','アコヤ貝から真珠を育てる'],['海女','athlete','素潜りで貝を獲る'],
  ['樹木医','sci','古木を治療する'],['蛇使い','animal','笛で蛇を操る'],
  ['ワニ捕獲業者','hunter','人里に出たワニを捕まえる'],['冒険家','explorer','未踏の地を目指す']]},
 {name:'裏稼業・アウトロー', jobs:[
  ['詐欺師','crim','口先で人を騙す'],['スリ','crim','気づかれずに財布を抜く'],
  ['泥棒','crim','忍び込んで盗む'],['密輸業者','crim','禁制品を運ぶ'],
  ['闇医者','doc','免許なしで治療する'],['情報屋','pi','情報を売り買いする'],
  ['賞金稼ぎ','hunter','懸賞金のかかった者を追う'],['用心棒','crim','腕っぷしで雇われる'],
  ['ギャンブラー','dil','賭けで生きる'],['傭兵','mil','金で戦う兵士'],
  ['運び屋','driver','何も聞かずに荷を届ける'],['贋作師','artist','名画の偽物を描く'],
  ['ブラックハッカー','it','システムに侵入する'],['トレジャーハンター','explorer','財宝を探す'],
  ['盗掘屋','anti','遺跡から副葬品を盗む'],['カルト教団員','occult','怪しげな教えを信じる'],
  ['夜逃げ屋','driver','依頼人を夜中に逃がす'],['便利屋','pi','頼まれれば何でもする'],
  ['金庫破り','crim','耳と指先でダイヤルを開ける'],['元ヤクザ','crim','足を洗ったはずの男']]},
 {name:'世界の珍職業', jobs:[
  ['プロの泣き屋','ent','葬儀で泣いて場を盛り上げる'],['ペットフード試食係','cook','ペットフードの味を確かめる'],
  ['ゴルフボールダイバー','sailor','池に沈んだボールを回収する'],['ウォータースライダーテスター','athlete','滑って安全と楽しさを確かめる'],
  ['フォーチュンクッキー作家','writer','おみくじの文言を書く'],['臭気判定士','sci','においを嗅ぎ分ける国家資格者'],
  ['観光ニンジャ','athlete','観光施設で忍者を演じる'],['クイズ作家','writer','クイズ番組の問題を作る'],
  ['電車の押し屋','athlete','満員電車に乗客を押し込む'],['人間カカシ','dil','畑に立って鳥を追い払う'],
  ['チーズ熟成士','cook','チーズを育て食べ頃を見極める'],['雇われ隠者','cleric','貴族の庭に住む装飾用の隠者'],
  ['ヘビ毒採取人','animal','毒蛇から毒を搾る'],['氷の彫刻家','artist','氷で作品を作る'],
  ['霊媒師','occult','霊を降ろして語らせる'],['エクソシスト','cleric','悪魔祓いを行う'],
  ['修道士','cleric','祈りと労働に生きる'],['神主','cleric','神社で神に仕える'],
  ['地図製作者','explorer','未知の土地を地図にする'],['宇宙飛行士','pilot','宇宙へ行く']]}
];

// ===== 追加職業（各分野 21〜50） =====
const EXTRA = [
 [['麻酔科医','doc','手術中の命を管理する医師'],['小児科医','doc','子どもを診る医師'],['産婦人科医','doc','妊娠・出産を診る医師'],
  ['放射線技師','sci','レントゲンやCTを撮る'],['臨床検査技師','sci','血液や細胞を検査する'],['理学療法士','nurse','リハビリで体の動きを取り戻させる'],
  ['作業療法士','nurse','日常生活の動作の回復を助ける'],['言語聴覚士','nurse','話す力・飲み込む力を訓練する'],['歯科医','doc','歯の治療を行う医師'],
  ['歯科技工士','craft','入れ歯や被せ物を作る'],['義肢装具士','craft','義手や義足を作る'],['介護福祉士','nurse','高齢者の生活を支える'],
  ['ホスピスの看護師','nurse','人生の最期に寄り添う'],['ドクターヘリの医師','doc','ヘリで現場へ駆けつける'],['船医','doc','長い航海に同乗する医師'],
  ['従軍医','doc','戦地で兵士を治療する'],['保健所の職員','nurse','感染症の広がりを食い止める'],['ウイルス研究者','sci','危険な病原体を扱う'],
  ['解剖学者','sci','人体の構造を研究する'],['病理医','doc','組織を顕微鏡で調べて診断する'],['催眠療法士','doc','催眠で心の奥に働きかける'],
  ['音楽療法士','music','音楽で心身を癒やす'],['ドゥーラ','nurse','出産する人に付き添い心を支える'],['シャーマン','occult','精霊と交信して病を癒やす'],
  ['スポーツトレーナー','athlete','選手の体を整える'],['夜間救急の受付','nurse','深夜の病院の窓口に座る'],['献血ルームの看護師','nurse','献血者から採血する'],
  ['グリーフケアのカウンセラー','doc','遺族の悲しみに寄り添う'],['医療通訳','writer','外国人の患者と医師をつなぐ'],['メディカルイラストレーター','artist','解剖図や医学のイラストを描く']],
 [['白バイ隊員','police','バイクで交通違反を取り締まる'],['機動隊員','police','暴動や災害の現場に出動する'],['科捜研の研究員','sci','科学で犯罪の証拠を解析する'],
  ['少年課の刑事','det','非行少年と向き合う'],['サイバー犯罪捜査官','it','ネット上の犯罪を追う'],['警察犬ハンドラー','animal','警察犬と組んで捜索する'],
  ['山岳救助隊員','explorer','遭難者を山から救い出す'],['レスキュー隊員','fire','災害現場で人命を救助する'],['水難救助隊員','sailor','水中で行方不明者を捜す'],
  ['入国審査官','police','空港で入国者を審査する'],['国税査察官（マルサ）','law','巨額の脱税を暴く'],['裁判所書記官','law','裁判の記録を作る'],
  ['弁護士','law','依頼人のために法廷で戦う'],['国選弁護人','law','国に選ばれて被告人を弁護する'],['保護観察官','law','罪を犯した人の立ち直りを見守る'],
  ['児童相談所の職員','nurse','子どもを虐待から守る'],['郵便配達員','driver','町の隅々まで手紙を届ける'],['気象台の職員','sci','天気や地震を観測する'],
  ['国会議員','law','国の法律を作る'],['政治家の秘書','biz','議員の裏方を一手に担う'],['市長','biz','市の行政のトップ'],
  ['選挙カーのウグイス嬢','ent','選挙カーで候補者の名前を呼びかける'],['自衛隊の戦闘機パイロット','pilot','空の守りを担う'],['潜水艦乗り','mil','何か月も深海に潜る'],
  ['狙撃手','mil','遠距離から標的を撃つ'],['軍楽隊員','music','式典で演奏する軍の音楽隊'],['グルカ兵','mil','ネパール出身の勇猛な兵士'],
  ['フランス外人部隊員','mil','国籍を問わず入隊できる部隊'],['テキサス・レンジャー','police','米テキサス州の伝統ある法執行官'],['シェリフ（保安官）','police','米国の郡の治安を守る']],
 [['数学者','sci','数の世界の謎に挑む'],['化学者','sci','物質の性質や反応を研究する'],['地質学者','sci','地層や岩石を調べる'],
  ['古生物学者','sci','恐竜などの化石を発掘する'],['人類学者','prof','人類の文化や進化を調べる'],['宗教学者','prof','世界の宗教を研究する'],
  ['神学者','cleric','神と信仰について研究する'],['哲学者','prof','存在や心の問題を考え抜く'],['心理学者','prof','人の心の仕組みを研究する'],
  ['社会学者','prof','社会や集団の動きを研究する'],['経済学者','prof','お金と市場の動きを研究する'],['建築史家','prof','古い建物の歴史を研究する'],
  ['美術史家','anti','美術品の来歴や価値を研究する'],['古文書学者','anti','古い文字や文書を読み解く'],['碑文研究者','anti','石に刻まれた文字を研究する'],
  ['錬金術史の研究家','occult','錬金術の歴史と文献を追う'],['魔女研究家','occult','魔女狩りや魔術の歴史を調べる'],['植物学者','sci','植物を分類し研究する'],
  ['菌類学者','sci','キノコやカビの専門家'],['昆虫学者','sci','虫を集めて研究する'],['鳥類学者','sci','鳥を観察し研究する'],
  ['海洋学者','sci','海流や海の環境を調べる'],['氷河学者','explorer','氷河を調査する'],['洞窟学者','explorer','洞窟を探検して調べる'],
  ['動物行動学者','sci','動物の行動を観察する'],['SETI研究者','sci','地球外知的生命の信号を探す'],['博物学者','explorer','世界を巡って自然物を集める'],
  ['文化財調査員','anti','工事現場などで遺跡を調べる'],['高校教師','prof','高校で教科を教える'],['塾講師','prof','受験生を指導する']],
 [['舞台俳優','ent','劇場で役を生きる'],['歌手','music','歌で人を魅了する'],['詩人','writer','言葉を磨いて詩を書く'],
  ['脚本家','writer','ドラマや映画の台本を書く'],['絵本作家','writer','子ども向けの絵本を作る'],['書道家','artist','筆で文字を芸術にする'],
  ['陶芸家','craft','土をこね、器を焼く'],['ガラス工芸家','craft','溶けたガラスを吹いて形にする'],['染物職人','craft','布を美しく染める'],
  ['バレエダンサー','ent','つま先で舞う'],['タップダンサー','ent','靴音でリズムを刻む'],['指揮者','music','オーケストラを導く'],
  ['バイオリニスト','music','弦を奏でる'],['クラブDJ','music','曲をつないでフロアを沸かせる'],['オペラ歌手','music','劇場に響く声で歌う'],
  ['ドラマー','music','バンドのリズムを支える'],['三味線奏者','music','三本の弦を弾く'],['和太鼓奏者','music','全身で太鼓を打つ'],
  ['バグパイプ奏者','music','スコットランドの伝統楽器を吹く'],['歌舞伎役者','ent','隈取りをして見得を切る'],['文楽の人形遣い','ent','三人がかりで人形を操る'],
  ['活動弁士','ent','無声映画に語りをつける'],['紙芝居屋','ent','街角で紙芝居を見せる'],['スタントマン','athlete','危険な場面を代わりに演じる'],
  ['着ぐるみアクター','athlete','着ぐるみの中に入って演じる'],['道化師（クラウン）','ent','おどけて笑いを誘う'],['火吹き芸人','ent','口から炎を吹く'],
  ['タトゥーアーティスト','artist','肌に絵を彫る'],['アニメーター','artist','絵を動かす'],['パントマイマー','ent','言葉を使わず動きだけで演じる']],
 [['アナウンサー','ent','ニュースを伝える'],['ニュースキャスター','ent','番組の顔として報道を伝える'],['お天気キャスター','ent','天気予報を伝える'],
  ['事件記者','journ','警察を回って事件を追う'],['政治記者','journ','政治家に張りついて取材する'],['スポーツ記者','journ','試合を取材して書く'],
  ['新聞社のデスク','journ','記者の原稿をまとめる'],['海外特派員','journ','海外に駐在して記事を送る'],['校閲者','writer','誤字や事実の誤りを確かめる'],
  ['出版社の営業','sales','本を書店に売り込む'],['コピーライター','writer','広告の文句を考える'],['放送作家','writer','番組の企画や台本を書く'],
  ['グルメライター','writer','食べ歩いて記事を書く'],['旅行作家','writer','旅をして紀行文を書く'],['映画評論家','writer','映画を批評する'],
  ['編集プロダクションの社員','writer','雑誌や本の制作を請け負う'],['テレビカメラマン','photo','番組や中継の映像を撮る'],['音声スタッフ','eng','マイクで現場の音を録る'],
  ['照明技師','eng','光で場面を演出する'],['AD（アシスタントディレクター）','journ','番組制作の雑務を走り回る'],['心霊番組のリサーチャー','journ','番組用に怪談や現場を調べる'],
  ['都市伝説ライター','writer','噂の真相を追って記事にする'],['ネットニュースの編集者','writer','話題のニュースを素早く配信する'],['ポッドキャスター','ent','音声番組を配信する'],
  ['同人作家','writer','自分の作品を即売会で頒布する'],['ファクトチェッカー','journ','デマや誤情報の真偽を検証する'],['空撮カメラマン','photo','空から風景を撮る'],
  ['野生動物写真家','photo','何日も待って動物を撮る'],['水中カメラマン','photo','海の中を撮る'],['ガジェットレビュアー','ent','新製品を試して紹介する']],
 [['会社員','biz','オフィスで働く'],['銀行員','biz','お金の流れを扱う'],['ホテルマン','biz','客をもてなす'],
  ['証券トレーダー','biz','秒単位で株を売買する'],['保険調査員','pi','保険金詐欺を見抜く'],['不動産屋','sales','部屋や土地を仲介する'],
  ['事故物件の調査員','pi','いわく付きの部屋に住んで確かめる'],['遺品整理士','biz','故人の遺品を整理する'],['特殊清掃員','craft','孤独死などの現場を清掃する'],
  ['メイド喫茶の店員','ent','メイド姿で客をもてなす'],['ホスト','ent','会話で客を楽しませる'],['キャバクラのキャスト','ent','夜の店で客をもてなす'],
  ['喫茶店のマスター','cook','こだわりのコーヒーを淹れる'],['パン職人','cook','早朝からパンを焼く'],['パティシエ','cook','洋菓子を作る'],
  ['ラーメン屋の店主','cook','一杯のスープに人生をかける'],['屋台の店主','cook','夜の街角で店を出す'],['コンビニ店員','biz','24時間営業の店を回す'],
  ['ペットショップ店員','animal','動物の世話と販売をする'],['花屋','craft','花を仕入れて束ねる'],['書店員','lib','本を選んで並べる'],
  ['オークショニア','sales','競売で値を競り上げる'],['宝石鑑定士','anti','宝石の本物と偽物を見分ける'],['ネイリスト','craft','爪を彩る'],
  ['ブライダルプランナー','biz','結婚式を企画する'],['テーラー（仕立屋）','craft','体に合わせて服を仕立てる'],['マッサージ師','nurse','手技で体をほぐす'],
  ['銭湯の番台','biz','銭湯の入口で客を迎える'],['旅館の女将','biz','老舗旅館を切り盛りする'],['実演販売士','sales','店頭で商品を実演して売る']],
 [['電気技師','eng','電気設備を扱う'],['機械整備士','eng','機械を直す'],['自動車整備士','eng','車を直す'],
  ['航空整備士','eng','飛行機を点検・整備する'],['システムエンジニア','it','システムを設計する'],['データサイエンティスト','it','大量のデータから答えを導く'],
  ['AI研究者','it','人工知能を開発する'],['セキュリティ監査人','it','システムの弱点を調べる'],['インフラエンジニア','it','サーバーやネットワークを守る'],
  ['溶接工','craft','火花を散らして金属をつなぐ'],['旋盤工','craft','金属を削って部品を作る'],['家具職人','craft','木で家具を作る'],
  ['畳職人','craft','畳を作り張り替える'],['刀鍛冶','craft','日本刀を鍛える'],['甲冑師','craft','鎧兜を作り修復する'],
  ['楽器職人','craft','楽器を作り修理する'],['靴職人','craft','手作業で靴を作る'],['活版印刷工','craft','活字を組んで印刷する'],
  ['トンネル掘削作業員','eng','地下深くを掘り進む'],['解体作業員','eng','建物を取り壊す'],['原子力発電所の技術者','eng','原子炉を管理する'],
  ['送電線の作業員','eng','鉄塔に登って送電線を直す'],['船大工','craft','木造船を造る'],['バス運転手','driver','乗客を乗せて路線を走る'],
  ['レーサー','driver','サーキットで速さを競う'],['重機オペレーター','driver','ショベルカーやクレーンを操る'],['ヘリコプター操縦士','pilot','ヘリで人や物を運ぶ'],
  ['熱気球パイロット','pilot','熱気球で空を飛ぶ'],['宇宙開発エンジニア','eng','ロケットや人工衛星を作る'],['エレベーター保守員','eng','エレベーターを点検する']],
 [['酪農家','farm','牛を育て乳を搾る'],['林業従事者','farm','森を育て木を切る'],['茶師','farm','茶葉を育て仕上げる'],
  ['棚田の稲作農家','farm','山の斜面で米を作る'],['果樹園の農家','farm','果物を育てる'],['炭焼き職人','craft','山にこもって炭を焼く'],
  ['猟犬の訓練士','animal','狩りの相棒となる犬を育てる'],['競走馬の厩務員','animal','競走馬の世話をする'],['騎手','athlete','馬に乗ってレースに出る'],
  ['カウボーイ','animal','馬に乗って牛を追う'],['ガウチョ','animal','南米の草原の牧童'],['トナカイ遊牧民','animal','北極圏でトナカイと暮らす'],
  ['マグロ漁船の乗組員','sailor','何か月も遠洋で漁をする'],['捕鯨船員','sailor','鯨を追う船に乗る'],['カニ漁師','sailor','荒れた冬の海でカニを獲る'],
  ['鵜匠','animal','鵜を操って鮎を獲る'],['水族館の飼育員','animal','海の生き物の世話をする'],['イルカトレーナー','animal','イルカと心を通わせる'],
  ['野生動物の保護官','hunter','野生動物とその生息地を守る'],['密猟監視員','hunter','アフリカで密猟者を取り締まる'],['害獣駆除業者','hunter','畑を荒らす獣を捕らえる'],
  ['きのこ採り名人','farm','山の天然きのこを見分けて採る'],['山菜採り','farm','山で山菜を採る'],['庭師','craft','庭木を手入れする'],
  ['盆栽職人','craft','小さな鉢に大自然を作る'],['造園家','artist','庭園を設計する'],['ワサビ農家','farm','清流でワサビを育てる'],
  ['樽職人','craft','ワインや酒の樽を作る'],['塩職人','craft','海水を煮詰めて塩を作る'],['天然氷の切り出し職人','craft','冬の池から氷を切り出す']],
 [['借金取り','crim','取り立てに来る'],['怪盗','crim','予告状を出して盗み出す'],['美術品泥棒','crim','美術館から名画を盗む'],
  ['偽札職人','crim','本物そっくりの紙幣を刷る'],['偽造パスポート屋','crim','偽の身分証を作る'],['地下格闘家','athlete','賭け試合で拳を振るう'],
  ['イカサマ師','crim','カードやダイスで不正をする'],['ノミ屋','crim','違法な賭けを取り仕切る'],['闇金業者','crim','法外な利息で金を貸す'],
  ['地上げ屋','crim','強引に土地を買い集める'],['総会屋','crim','株主総会で企業を脅す'],['ダフ屋','crim','チケットを高値で転売する'],
  ['密航業者','sailor','人を密かに海外へ運ぶ'],['海賊','sailor','海で船を襲う'],['山賊','crim','山道で旅人を襲う'],
  ['殺し屋','crim','依頼を受けて命を狙う'],['始末屋','crim','事件の痕跡を消す'],['スパイ','pi','他国の機密を探る'],
  ['二重スパイ','pi','二つの組織を同時に裏切る'],['産業スパイ','pi','企業の技術を盗み出す'],['脱獄囚','crim','刑務所から逃げてきた'],
  ['指名手配犯','crim','顔写真が街中に貼られている'],['潜入捜査官','det','犯罪組織に身分を偽って潜り込む'],['ハニートラップ要員','ent','色仕掛けで情報を引き出す'],
  ['偽霊能者','occult','霊能力を装って金を取る'],['インチキ宗教の教祖','occult','信者から財産を巻き上げる'],['闇オークションの仲介人','sales','表に出せない品の取引を仲介する'],
  ['裏カジノのディーラー','ent','違法カジノでカードを配る'],['武器商人','sales','紛争地に武器を売る'],['スカベンジャー','dil','廃墟やゴミから使える物を漁る']],
 [['寝具テスター','dil','寝心地を確かめるために眠る'],['チョコレート試食係','cook','新作チョコの味を確かめる'],['謝罪代行','ent','依頼人に代わって謝りに行く'],
  ['別れさせ屋','pi','依頼を受けて恋人たちを別れさせる'],['お化け屋敷のお化け役','ent','暗闇で客を驚かせる'],['ドラマのエキストラ','ent','通行人などで画面の隅に映る'],
  ['生身のマネキン','ent','ショーウィンドウで動かずに立つ'],['ボディダブル','ent','映画で俳優の体の代役をする'],['パーツモデル','ent','手や足だけで広告に出る'],
  ['メタバース建築家','it','仮想空間に建物を建てる'],['ゴキブリ飼育員','animal','殺虫剤の試験用にゴキブリを育てる'],['恐竜骨格の標本師','craft','化石を組み立てて骨格標本にする'],
  ['剥製師','craft','動物を生きた姿のまま残す'],['墓守','cleric','墓地を管理し見回る'],['鐘つき','cleric','教会や寺の鐘をつく'],
  ['夢占い師','occult','見た夢から運命を読む'],['儀式魔術師','occult','古い魔術書の儀式を行う'],['ダウザー','occult','振り子や棒で水脈や失せ物を探す'],
  ['ゴーストハンター','occult','心霊現象を機材で調査する'],['自称吸血鬼ハンター','occult','吸血鬼の存在を信じて追い続ける'],['怪談師','ent','怪談を語って聞かせる'],
  ['お祓い代行','cleric','依頼を受けて土地や物を祓う'],['巫女','cleric','神社で神事に奉仕する'],['イタコ','occult','死者の言葉を伝える青森の霊媒'],
  ['山伏','cleric','山にこもって修行する修験者'],['僧侶','cleric','寺で経を読み、人を弔う'],['神父','cleric','教会でミサを行う'],
  ['仙人を目指す修行者','cleric','山奥で仙人になる修行をする'],['クライオニクス技術者','sci','遺体を冷凍保存して未来の蘇生を待つ'],['宇宙葬プランナー','biz','遺灰を宇宙へ送る']]
];
EXTRA.forEach((list, i) => CATS[i].jobs.push(...list));
const SIDES = 50;

// ===== 公式職業（6版）の名前と、職業ごとの当てはめ先 =====
// 同じ公式職業になる分類はひとつにまとめる
const ALIAS = { det:'police', sci:'prof', lib:'anti', photo:'artist', hunter:'farm' };
CATS.forEach(c => c.jobs.forEach(j => { if(ALIAS[j[1]]) j[1] = ALIAS[j[1]]; }));
Object.keys(ALIAS).forEach(k => delete LABELS[k]);
Object.assign(LABELS, {
  doc:'医師', nurse:'看護師', police:'警官・刑事', pi:'私立探偵', law:'法律家', mil:'自衛官（陸上自衛隊員）',
  fire:'消防士', prof:'大学教授', anti:'古物研究家', writer:'作家', journ:'ジャーナリスト', artist:'芸術家（基本）',
  ent:'タレント', music:'ミュージシャン', athlete:'DEX系アスリート', cleric:'宗教家', occult:'超心理学者',
  eng:'エンジニア', it:'コンピューター技術者', craft:'メカニック', driver:'ドライバー', pilot:'パイロット',
  sailor:'水産業従事者', farm:'農林業従事者', animal:'アニマルセラピスト', explorer:'冒険家教授', cook:'料理人',
  biz:'ビジネスマン', sales:'セールスマン', crim:'暴力団組員', dil:'放浪者',
  surgeon:'外科医・歯科医', paramedic:'救急救命士', psych:'精神科医', blackdoc:'闇医者', therapist:'メンタルセラピスト',
  coast:'海上保安官', forensic:'科学捜査研究員', rescue:'山岳救助隊員', navy:'自衛官（海上自衛隊員）',
  milpilot:'自衛官（自衛隊パイロット）', pmc:'民間軍事会社メンバー', designer:'デザイナー', fashion:'ファッション系芸術家',
  dancer:'ダンサー', announcer:'アナウンサー', comedian:'コメディアン', sporttalent:'スポーツタレント',
  nettalent:'ネットタレント', actor:'俳優', producer:'プロデューサー・マネージャー', athleteStr:'STR系アスリート',
  athleteCon:'CON系アスリート', critic:'評論家', ghost:'ゴーストハンター', medium:'占い師・スピリチュアリスト・霊媒師',
  butler:'執事・メイド', service:'対面接客業', shop:'商店主・店員', gambler:'ギャンブラー', fraud:'経済犯罪者',
  rogue:'ストリート・ローグ', netcrime:'ネット犯罪者', bodyguard:'用心棒', thief:'犯罪者', fanatic:'狂信者',
  politician:'公選職', mountain:'人間山脈', videojourn:'ビデオジャーナリスト', tribe:'トライブ・メンバー'
});
const OVERRIDE = {
  surgeon:['外科医','歯科医','麻酔科医'], paramedic:['救急救命士'], psych:['精神科医','催眠療法士'],
  therapist:['臨床心理士','グリーフケアのカウンセラー','音楽療法士','アロマセラピスト'], blackdoc:['闇医者'],
  coast:['海上保安官','水難救助隊員'], forensic:['科捜研の研究員','鑑識官','法医昆虫学者','法医学者'],
  rescue:['山岳救助隊員'], navy:['潜水艦乗り'], milpilot:['自衛隊の戦闘機パイロット'], pmc:['傭兵','フランス外人部隊員'],
  designer:['アニメーター','メディカルイラストレーター','造園家','特殊メイクアーティスト'],
  fashion:['美容師','ネイリスト','テーラー（仕立屋）'], dancer:['ベリーダンサー','バレエダンサー','タップダンサー'],
  announcer:['アナウンサー','ニュースキャスター','お天気キャスター','競馬実況アナウンサー','選挙カーのウグイス嬢','ラジオDJ'],
  comedian:['落語家','道化師（クラウン）','怪談師','腹話術師'], sporttalent:['観光ニンジャ'],
  nettalent:['動画配信者','VTuber','ゲーム実況者','ASMR配信者','インフルエンサー','ポッドキャスター','ガジェットレビュアー','心霊スポット配信者'],
  actor:['舞台俳優','声優','歌舞伎役者','ドラマのエキストラ','ボディダブル','お化け屋敷のお化け役','着ぐるみアクター','レンタル家族','結婚式の代理出席人','謝罪代行'],
  producer:['テレビディレクター','AD（アシスタントディレクター）','映画監督'],
  athleteStr:['地下格闘家','電車の押し屋'], athleteCon:['海女'], critic:['映画評論家'],
  ghost:['ゴーストハンター','自称吸血鬼ハンター'],
  medium:['呪医（ウィッチドクター）','占い師','霊媒師','シャーマン','偽霊能者','夢占い師','ダウザー','イタコ'],
  butler:['執事','メイド喫茶の店員'],
  service:['ホテルマン','コンシェルジュ','ホスト','キャバクラのキャスト','アイスホテルの従業員','旅館の女将','銭湯の番台','ブライダルプランナー','夜間救急の受付','プロの添い寝屋','ハニートラップ要員'],
  craft:['電気技師','機械整備士','自動車整備士','航空整備士','ジェットコースター点検員','エレベーター保守員','解体作業員','トンネル掘削作業員','送電線の作業員'],
  artist:['陶芸家','ガラス工芸家','染物職人','人形師','盆栽職人','剥製師','恐竜骨格の標本師'],
  shop:['花屋','書店員','ペットショップ店員','コンビニ店員','質屋','古着バイヤー'],
  gambler:['ギャンブラー','イカサマ師','裏カジノのディーラー','ノミ屋'],
  fraud:['詐欺師','闇金業者','総会屋','地上げ屋','偽札職人'], rogue:['スリ','ダフ屋'], netcrime:['ブラックハッカー'],
  bodyguard:['用心棒','殺し屋','始末屋','賞金稼ぎ'],
  thief:['泥棒','金庫破り','怪盗','美術品泥棒','密輸業者','偽造パスポート屋','脱獄囚','指名手配犯','山賊'],
  fanatic:['カルト教団員','インチキ宗教の教祖'], politician:['国会議員','市長'], mountain:['SP（要人警護）'],
  videojourn:['ドキュメンタリー作家','テレビカメラマン'], tribe:['トナカイ遊牧民','ラクダの隊商']
};
const JOB_TO = {}; Object.keys(OVERRIDE).forEach(l => OVERRIDE[l].forEach(n => JOB_TO[n] = l));
CATS.forEach(c => c.jobs.forEach(j => { if(JOB_TO[j[0]]) j[1] = JOB_TO[j[0]]; }));

// ===== 変わった職業のオリジナル職業技能案（公式ではない、このツール独自の案） =====
const ORIGINAL = {
  'ボーンセッター':'医学、応急手当、生物学、心理学、信用、組み付き、聞き耳、歴史',
  'ヒル療法士':'医学、生物学、博物学、薬学、応急手当、オカルト、歴史、説得',
  '法医昆虫学者':'生物学、医学、化学、目星、博物学、法律、写真術、図書館',
  'エンバーマー':'医学、化学、生物学、芸術（化粧）、製作（遺体修復）、薬学、心理学、信用',
  '治験ボランティア':'医学、薬学、心理学、聞き耳、信用、言いくるめ、値切り、母国語',
  '王室の白鳥調査官':'博物学、生物学、操縦（ボート）、水泳、ナビゲート、目星、法律、歴史',
  'ロイヤルガード':'芸術（儀仗）、ライフル、聞き耳、目星、回避、信用、乗馬、ほかの言語（英語）',
  'スイス衛兵':'芸術（儀仗）、ほかの言語（イタリア語）、目星、聞き耳、回避、歴史、杖、組み付き',
  '灯台守':'機械修理、電気修理、天文学、ナビゲート、操縦（ボート）、聞き耳、目星、応急手当',
  'ミイラ研究者':'考古学、歴史、化学、医学、生物学、ほかの言語（古代エジプト語）、オカルト、図書館',
  '隕石ハンター':'地質学、天文学、目星、ナビゲート、値切り、運転、物理学、サバイバル（砂漠）',
  'UFO研究家':'オカルト、天文学、写真術、図書館、心理学、電子工学、聞き耳、説得',
  '未確認生物学者':'生物学、博物学、追跡、写真術、オカルト、目星、隠れる、ナビゲート',
  '暗号解読者':'コンピューター、ほかの言語、歴史、図書館、物理学、電子工学、心理学、目星',
  'SETI研究者':'天文学、物理学、電子工学、コンピューター、ほかの言語（英語）、図書館、オカルト、説得',
  '影絵芝居師':'芸術（影絵）、製作（人形）、芸術（物語）、ほかの言語、歴史、聞き耳、オカルト、言いくるめ',
  'ヨーデル歌手':'芸術（歌唱）、聞き耳、登攀、ほかの言語（ドイツ語）、信用、説得、歴史、博物学',
  'ホーミー歌手':'芸術（歌唱）、乗馬、聞き耳、ほかの言語（モンゴル語）、博物学、信用、歴史、オカルト',
  '調香師':'化学、製作（香水）、生物学、博物学、芸術（調香）、目星、聞き耳、値切り',
  '活動弁士':'芸術（話術）、芸術（演技）、母国語、歴史、聞き耳、心理学、信用、言いくるめ',
  '紙芝居屋':'芸術（話術）、芸術（絵画）、製作（駄菓子）、信用、心理学、値切り、運転、聞き耳',
  '火吹き芸人':'芸術（大道芸）、化学、応急手当、回避、投擲、跳躍、信用、言いくるめ',
  'バグパイプ奏者':'芸術（楽器演奏）、聞き耳、ほかの言語（英語）、歴史、信用、説得、登攀、目星',
  'ストームチェイサー':'運転、写真術、物理学、ナビゲート、目星、電子工学、応急手当、聞き耳',
  '行列並び代行':'聞き耳、目星、心理学、隠れる、信用、値切り、母国語、コンピューター',
  'レンタル家族':'芸術（演技）、変装、言いくるめ、心理学、信用、説得、聞き耳、母国語',
  'アイスホテルの従業員':'製作（氷彫刻）、応急手当、信用、心理学、ほかの言語（英語）、サバイバル（雪原）、機械修理、説得',
  '事故物件の調査員':'オカルト、聞き耳、目星、写真術、心理学、法律、図書館、電気修理',
  '特殊清掃員':'化学、生物学、目星、医学、聞き耳、機械修理、心理学、隠す',
  'プロの添い寝屋':'心理学、精神分析、聞き耳、信用、説得、言いくるめ、応急手当、芸術（話術）',
  'ゴンドリエーレ':'操縦（ボート）、芸術（歌唱）、ナビゲート、ほかの言語（イタリア語）、歴史、水泳、信用、値切り',
  '結婚式の代理出席人':'芸術（演技）、変装、言いくるめ、信用、心理学、説得、聞き耳、芸術（スピーチ）',
  'ジェットコースター点検員':'機械修理、電気修理、登攀、目星、聞き耳、物理学、跳躍、応急手当',
  '花火師':'化学、製作（花火）、物理学、芸術（デザイン）、投擲、応急手当、電気修理、法律',
  'からくり人形師':'製作（からくり）、機械修理、物理学、芸術（人形）、歴史、目星、電子工学、値切り',
  '刀鍛冶':'製作（刀剣）、化学、物理学、日本刀、歴史、目星、芸術（刀剣鑑定）、経理',
  '甲冑師':'製作（甲冑）、歴史、考古学、目星、芸術（装飾）、機械修理、値切り、図書館',
  '伝書鳩の飼育家':'生物学、博物学、ナビゲート、天文学、目星、追跡、聞き耳、歴史',
  'ペンギンの数え係':'生物学、博物学、写真術、サバイバル（極地）、目星、コンピューター、ナビゲート、操縦（ボート）',
  'トリュフハンター':'博物学、生物学、追跡、目星、聞き耳、値切り、地質学、隠れる',
  'ひよこ鑑定士':'生物学、目星、博物学、医学、値切り、信用、聞き耳、経理',
  'ラクダの隊商':'乗馬、ナビゲート、天文学、値切り、サバイバル（砂漠）、ほかの言語（アラビア語）、目星、ライフル',
  '鷹匠':'博物学、生物学、追跡、乗馬、目星、聞き耳、芸術（鷹狩り）、歴史',
  '蛇使い':'生物学、芸術（笛）、博物学、薬学、応急手当、回避、言いくるめ、値切り',
  'ワニ捕獲業者':'組み付き、生物学、追跡、水泳、操縦（ボート）、博物学、応急手当、回避',
  'トナカイ遊牧民':'乗馬、追跡、博物学、サバイバル（極地）、ナビゲート、ライフル、値切り、ほかの言語（サーミ語）',
  '鵜匠':'博物学、生物学、操縦（ボート）、芸術（鵜飼い）、目星、歴史、水泳、信用',
  '天然氷の切り出し職人':'重機械操作、製作（氷）、物理学、博物学、登攀、水泳、応急手当、目星',
  '密猟監視員':'追跡、ライフル、サバイバル（サバンナ）、博物学、運転、ナビゲート、隠れる、ほかの言語',
  '怪盗':'鍵開け、変装、忍び歩き、隠れる、登攀、跳躍、言いくるめ、芸術（予告状）',
  '金庫破り':'鍵開け、聞き耳、機械修理、電気修理、物理学、忍び歩き、隠れる、目星',
  '盗掘屋':'考古学、歴史、鍵開け、隠す、登攀、目星、値切り、ナビゲート',
  '夜逃げ屋':'運転、隠す、忍び歩き、値切り、心理学、ナビゲート、法律、聞き耳',
  'スカベンジャー':'目星、機械修理、電気修理、値切り、隠れる、聞き耳、登攀、追跡',
  'プロの泣き屋':'芸術（演技）、心理学、聞き耳、信用、説得、変装、言いくるめ、母国語',
  'ペットフード試食係':'製作（料理）、生物学、化学、薬学、目星、聞き耳、博物学、母国語',
  'ゴルフボールダイバー':'水泳、目星、ナビゲート、機械修理、博物学、隠れる、値切り、応急手当',
  'ウォータースライダーテスター':'水泳、回避、跳躍、物理学、機械修理、目星、応急手当、登攀',
  'フォーチュンクッキー作家':'芸術（文学）、母国語、ほかの言語、心理学、オカルト、言いくるめ、図書館、製作（菓子）',
  '臭気判定士':'化学、生物学、医学、目星、聞き耳、薬学、物理学、法律',
  '観光ニンジャ':'忍び歩き、隠れる、跳躍、登攀、投擲、変装、回避、芸術（演技）',
  'クイズ作家':'図書館、歴史、博物学、母国語、心理学、コンピューター、芸術（文学）、オカルト',
  '電車の押し屋':'組み付き、回避、聞き耳、目星、心理学、信用、応急手当、法律',
  '人間カカシ':'隠れる、聞き耳、目星、博物学、投擲、忍び歩き、変装、生物学',
  'チーズ熟成士':'製作（チーズ）、化学、生物学、目星、値切り、経理、ほかの言語、歴史',
  '雇われ隠者':'オカルト、博物学、歴史、隠れる、心理学、説得、芸術（瞑想）、図書館',
  'ヘビ毒採取人':'生物学、薬学、医学、応急手当、博物学、回避、目星、化学',
  '氷の彫刻家':'芸術（彫刻）、製作（氷彫刻）、目星、物理学、化学、重機械操作、値切り、運転',
  'エクソシスト':'オカルト、ほかの言語（ラテン語）、心理学、精神分析、説得、信用、歴史、医学',
  '地図製作者':'ナビゲート、地質学、天文学、芸術（製図）、写真術、目星、登攀、博物学',
  '宇宙飛行士':'操縦（宇宙船）、物理学、天文学、機械修理、電子工学、医学、応急手当、ほかの言語（英語・ロシア語）',
  '寝具テスター':'聞き耳、心理学、生物学、医学、目星、母国語、値切り、信用',
  'チョコレート試食係':'製作（菓子）、化学、生物学、目星、聞き耳、ほかの言語、経理、歴史',
  '謝罪代行':'言いくるめ、信用、説得、心理学、芸術（演技）、変装、法律、母国語',
  '別れさせ屋':'言いくるめ、変装、心理学、追跡、忍び歩き、写真術、説得、隠れる',
  'お化け屋敷のお化け役':'隠れる、忍び歩き、変装、芸術（演技）、回避、聞き耳、心理学、オカルト',
  'ドラマのエキストラ':'芸術（演技）、変装、隠れる、聞き耳、目星、心理学、信用、運転',
  '生身のマネキン':'芸術（演技）、隠れる、目星、聞き耳、変装、心理学、忍び歩き、回避',
  'ボディダブル':'芸術（演技）、変装、回避、跳躍、乗馬、水泳、運転、登攀',
  'パーツモデル':'芸術（モデル）、変装、製作（ネイル・化粧）、目星、信用、心理学、値切り、写真術',
  'メタバース建築家':'コンピューター、芸術（デザイン）、電子工学、物理学、製作（3Dモデル）、図書館、経理、ほかの言語（英語）',
  'ゴキブリ飼育員':'生物学、化学、薬学、博物学、目星、追跡、隠れる、応急手当',
  '恐竜骨格の標本師':'製作（標本）、生物学、地質学、考古学、目星、重機械操作、図書館、歴史',
  '剥製師':'製作（剥製）、生物学、化学、薬学、目星、博物学、芸術（彫刻）、値切り',
  '墓守':'聞き耳、目星、忍び歩き、オカルト、歴史、隠れる、追跡、応急手当',
  '鐘つき':'聞き耳、登攀、芸術（鐘）、機械修理、天文学、歴史、オカルト、信用',
  '夢占い師':'オカルト、心理学、精神分析、言いくるめ、説得、信用、芸術（演技）、図書館',
  '儀式魔術師':'オカルト、ほかの言語（ラテン語）、図書館、歴史、天文学、化学、隠す、芸術（儀式）',
  'ダウザー':'オカルト、地質学、目星、聞き耳、ナビゲート、博物学、物理学、説得',
  '自称吸血鬼ハンター':'オカルト、歴史、図書館、追跡、隠れる、投擲、杖、応急手当',
  '怪談師':'芸術（話術）、オカルト、心理学、聞き耳、歴史、言いくるめ、説得、図書館',
  'お祓い代行':'オカルト、説得、信用、心理学、歴史、聞き耳、目星、芸術（祝詞）',
  'イタコ':'オカルト、芸術（演技）、心理学、精神分析、聞き耳、言いくるめ、信用、ほかの言語（方言）',
  '山伏':'登攀、サバイバル（山）、オカルト、跳躍、博物学、応急手当、ナビゲート、芸術（法螺貝）',
  '仙人を目指す修行者':'オカルト、博物学、登攀、薬学、隠れる、精神分析、跳躍、芸術（瞑想）',
  'クライオニクス技術者':'医学、化学、生物学、物理学、機械修理、電気修理、薬学、コンピューター',
  '宇宙葬プランナー':'説得、信用、経理、天文学、物理学、心理学、法律、値切り'
};

// ===== 表示モード：false＝個人用（公式の職業技能を表示）、true＝共有用（職業技能の欄を出さない） =====
const SHARE_MODE = true;

// ===== 6版の職業技能（個人用のみ） =====
const DEFAULT_SKILLS = {
/* 共有用のため職業技能データは含みません */
};

// ===== 保存（このブラウザ内） =====
const KEY = 'cocJobDiceShare.v1';
function load(){ try{ const v = JSON.parse(localStorage.getItem(KEY)); if(v && v.data) return v; }catch(e){} return null; }
function save(){ try{ localStorage.setItem(KEY, JSON.stringify(state)); }catch(e){} }
const state = load() || { ver:'7', data:{'6':{}, '7':{}}, history:[] };
state.data['6'] = state.data['6'] || {}; state.data['7'] = state.data['7'] || {};
state.history = state.history || [];
state.ver = '6'; // 版の切り替えはなし（データはひとつだけ）

function occ(label){
  const d = state.data[state.ver][label] || {};
  const skills = (d.skills !== undefined ? d.skills : (DEFAULT_SKILLS[label] || ''));
  return { name: (d.name || '').trim() || LABELS[label], skills: SHARE_MODE ? '' : skills.trim() };
}
// 括弧の中の「、」では区切らない
function splitTop(s){
  const out = []; let depth = 0, buf = '';
  for(const ch of s){
    if('（('.includes(ch)) depth++;
    if('）)'.includes(ch)) depth = Math.max(0, depth - 1);
    if(depth === 0 && '、,，'.includes(ch)){ if(buf.trim()) out.push(buf.trim()); buf = ''; }
    else buf += ch;
  }
  if(buf.trim()) out.push(buf.trim());
  return out;
}
// 1行目など＝必ず取る技能（chips）、「＋」で始まる行＝選択式の補足（extras）
function parseSkills(s){
  const chips = [], extras = [];
  String(s || '').split(/\n+/).map(l => l.trim()).filter(Boolean)
    .forEach(l => { if(/^[＋+]/.test(l)) extras.push(l); else chips.push(...splitTop(l)); });
  return {chips, extras};
}
// 検索・候補用：選択肢の技能も含めて一つずつに分ける
function splitSkills(s){
  const {chips, extras} = parseSkills(s);
  const fromExtras = extras.flatMap(l => /[：:]/.test(l) ? splitTop(l.replace(/^[^：:]*[：:]/, '')) : []);
  return [...chips, ...fromExtras].flatMap(t => t.split(/\s+or\s+/)).map(t => t.trim()).filter(Boolean);
}

// ===== 共通 =====
const $ = id => document.getElementById(id);
function el(tag, attrs, ...kids){
  const e = document.createElement(tag);
  for(const k in (attrs||{})){ if(k === 'class') e.className = attrs[k]; else e.setAttribute(k, attrs[k]); }
  kids.flat().forEach(c => e.append(c instanceof Node ? c : document.createTextNode(c)));
  return e;
}
function toast(msg){ const t = $('toast'); t.textContent = msg; t.classList.add('show'); setTimeout(() => t.classList.remove('show'), 1600); }
async function copyText(text){
  try{ await navigator.clipboard.writeText(text); }
  catch(e){ const ta = el('textarea'); ta.value = text; document.body.append(ta); ta.select(); document.execCommand('copy'); ta.remove(); }
  toast('コピーしました');
}
function rand(n){ const a = new Uint32Array(1); crypto.getRandomValues(a); return a[0] % n + 1; }


// ===== タブ =====
document.querySelector('nav.tabs').addEventListener('click', e => {
  const t = e.target.dataset.tab; if(!t) return; showTab(t);
});
function showTab(t){
  document.querySelectorAll('nav.tabs button').forEach(b => b.classList.toggle('on', b.dataset.tab === t));
  ['dice','input','table'].forEach(x => $('tab-' + x).classList.toggle('hidden', x !== t));
}

// ===== ダイス =====
const cur = { c:null, j:null };
function animate(id, sides, final){
  return new Promise(res => {
    const box = $(id); let n = 0;
    const timer = setInterval(() => {
      box.textContent = rand(sides);
      if(++n >= 12){ clearInterval(timer); box.textContent = final; res(); }
    }, 50);
  });
}
let busy = false;
async function roll1(){
  if(busy) return; busy = true;
  const c = rand(10); await animate('d1', 10, c);
  cur.c = c; cur.j = null; $('d2').textContent = '-';
  $('roll2').disabled = false; busy = false; showResult();
}
async function roll2(){
  if(busy || !cur.c) return; busy = true;
  const j = rand(SIDES); await animate('d2', SIDES, j);
  cur.j = j; busy = false; showResult(); addHistory();
}
// ===== 取得したい技能から振る =====
function norm(s){ return String(s).replace(/[\s　（）()％%0-9０-９]/g, '').toLowerCase(); }
function wishSkills(){ return ['w1','w2','w3'].map(id => norm($(id).value)).filter(Boolean); }
function candidates(){
  const ws = wishSkills(); if(!ws.length) return {ws, list:[]};
  const all = document.querySelector('input[name="wmode"]:checked').value === 'all';
  const list = [];
  CATS.forEach((c, ci) => c.jobs.forEach((j, ji) => {
    const sk = splitSkills(occ(j[1]).skills).map(norm);
    if(!sk.length) return;
    const has = w => sk.some(s => s.includes(w));
    if(all ? ws.every(has) : ws.some(has)) list.push([ci + 1, ji + 1]);
  }));
  return {ws, list};
}
function updateWish(){
  const {ws, list} = candidates();
  $('wRoll').disabled = !list.length;
  $('wRoll').textContent = list.length ? `候補 ${list.length} 件から 1D${list.length} で振る` : '候補から振る';
  $('wInfo').textContent = !ws.length ? '技能を入力してください'
    : list.length ? '' : '該当する職業がありません（職業技能が未入力の公式職業は候補になりません）';
}
function updateSkillList(){
  const set = new Set();
  Object.keys(LABELS).forEach(l => splitSkills(occ(l).skills).forEach(s => set.add(s)));
  const dl = $('skillList'); dl.innerHTML = '';
  [...set].sort().forEach(s => dl.append(el('option', {value:s})));
}
['w1','w2','w3'].forEach(id => $(id).addEventListener('input', updateWish));
document.querySelectorAll('input[name="wmode"]').forEach(r => r.addEventListener('change', updateWish));
$('wRoll').onclick = async () => {
  if(busy) return;
  const {ws, list} = candidates(); if(!list.length) return;
  busy = true;
  const roll = rand(list.length);
  await animate('d2', list.length, roll);
  const [c, j] = list[roll - 1];
  cur.c = c; cur.j = j; cur.wish = {n:list.length, roll, skills:ws};
  $('d1').textContent = c; $('d2').textContent = j;
  busy = false; showResult(); addHistory();
};

$('roll1').onclick = () => { cur.wish = null; roll1(); };
$('roll2').onclick = roll2;
$('rollAll').onclick = async () => { cur.wish = null; await roll1(); await roll2(); };
$('mGo').onclick = () => {
  const c = parseInt($('m1').value, 10), j = parseInt($('m2').value, 10);
  if(!(c >= 1 && c <= 10)){ toast('分野は1〜10で入れてください'); return; }
  if(!(j >= 1 && j <= SIDES)){ toast(`職業は1〜${SIDES}で入れてください`); return; }
  cur.wish = null; cur.c = c; cur.j = j; $('d1').textContent = c; $('d2').textContent = j; $('roll2').disabled = false;
  showResult(); addHistory();
};

function showResult(){
  const r = $('result'); r.classList.remove('hidden');
  const cat = CATS[cur.c - 1];
  $('rStep').textContent = cur.wish
    ? `希望技能モード：候補 ${cur.wish.n} 件を 1D${cur.wish.n} → 出目 ${cur.wish.roll}（${cat.name}）`
    : `分野 ${cur.c}：${cat.name}` + (cur.j ? `　／　職業 ${cur.j}` : '　→ 次は1D50で職業を決めましょう');
  const box = $('rOcc'); box.innerHTML = '';
  if(!cur.j){ $('rJob').textContent = '？？？'; $('rDesc').textContent = ''; $('copy').disabled = true; $('toInput').disabled = true; return; }
  const [job, label, desc] = cat.jobs[cur.j - 1];
  const o = occ(label);
  $('rJob').textContent = job; $('rDesc').textContent = desc;
  $('copy').disabled = false; $('toInput').disabled = false;
  box.append(el('h3', {}, `公式職業：${o.name}`));
  const dl = el('dl');
  if(SHARE_MODE) dl.classList.add('hidden');
  const {chips, extras} = parseSkills(o.skills);
  const hitStyle = {style:'background:var(--accent);color:var(--accent-ink);border-color:var(--accent)'};
  const isHit = s => cur.wish && cur.wish.skills.some(w => norm(s).includes(w));
  dl.append(el('dt', {}, '職業技能'),
    el('dd', {}, (chips.length || extras.length)
      ? el('div', {},
          el('div', {class:'skills'}, chips.map(s => el('span', isHit(s) ? hitStyle : {}, s))),
          extras.map(l => el('div', {style:'margin-top:6px;font-size:.9rem' + (isHit(l) ? ';color:var(--accent);font-weight:bold' : '')}, l)))
      : el('span', {class:'warn'}, '未入力です。「職業技能の入力」タブで入力すると、ここに表示されます。')));
  box.append(dl);
  if(ORIGINAL[job]){
    box.append(el('div', {style:'border-top:1px dashed var(--line);margin-top:12px;padding-top:12px'},
      el('h3', {style:'font-size:1.05rem;margin:0 0 4px'}, 'オリジナル職業技能案'),
      el('p', {class:'note', style:'margin:0 0 8px'}, '公式職業とは別に、この職業らしさを出したいときの案です（公式ルールではありません。使うかどうかはKPと相談してください）。'),
      el('div', {class:'skills'}, splitTop(ORIGINAL[job]).map(s => el('span', isHit(s) ? hitStyle : {}, s)))));
  }
}
function resultText(){
  const cat = CATS[cur.c - 1]; const [job, label, desc] = cat.jobs[cur.j - 1]; const o = occ(label);
  return `【職業ダイス】分野 ${cur.c}：${cat.name}／職業 ${cur.j}：${job}\n` +
         `どんな仕事：${desc}\n` +
         `公式職業：${o.name}` +
         (SHARE_MODE ? '' : `\n職業技能：${(() => { const p = parseSkills(o.skills); return [p.chips.join('、'), ...p.extras].filter(Boolean).join('\n') || '未入力'; })()}`) +
         (ORIGINAL[job] ? `\nオリジナル職業技能案：${ORIGINAL[job]}` : '');
}
$('copy').onclick = () => copyText(resultText());
$('toInput').onclick = () => {
  const label = CATS[cur.c - 1].jobs[cur.j - 1][1];
  showTab('input');
  const card = document.querySelector(`[data-label="${label}"]`);
  if(card){ card.scrollIntoView({behavior:'smooth', block:'center'}); const f = card.querySelector('textarea'); if(f) f.focus(); }
};
$('copyPalette').onclick = () => copyText('1D10 【職業ダイス】分野を決める\n1D50 【職業ダイス】職業を決める');

function addHistory(){
  const cat = CATS[cur.c - 1]; const [job, label] = cat.jobs[cur.j - 1];
  state.history.unshift(`${cur.c}-${cur.j}　${job}（${cat.name}）→ ${occ(label).name}`);
  state.history = state.history.slice(0, 20); save(); renderHistory();
}
function renderHistory(){
  const h = $('history'); h.innerHTML = '';
  if(!state.history.length){ h.append(el('li', {}, 'まだありません')); return; }
  state.history.forEach(s => h.append(el('li', {}, s)));
}

// ===== 入力画面 =====
function jobsOf(label){
  const out = []; CATS.forEach(c => c.jobs.forEach(j => { if(j[1] === label) out.push(j[0]); })); return out;
}
let saveTimer;
function renderInput(){
  const g = $('inputGrid'); g.innerHTML = '';
  Object.keys(LABELS).forEach(label => {
    const d = state.data[state.ver][label] || {};
    const name = el('input', {placeholder: LABELS[label]}); name.value = d.name || '';
    const skills = el('textarea', {placeholder:'例：〇〇、〇〇、〇〇'}); skills.value = occ(label).skills;
    const card = el('div', {class:'card' + (skills.value.trim() ? ' filled' : ''), 'data-label':label},
      el('strong', {}, LABELS[label]),
      el('label', {}, '表示する職業名（変えたいときだけ）'), name,
      el('label', {}, '職業技能（書き換えると自分用に保存されます）'), skills,
      el('div', {class:'jobs'}, '該当する職業：' + jobsOf(label).join('、')));
    const update = () => {
      state.data[state.ver][label] = { name:name.value, skills:skills.value };
      card.classList.toggle('filled', !!skills.value.trim());
      clearTimeout(saveTimer); saveTimer = setTimeout(() => { save(); updateSkillList(); updateWish(); }, 300);
      if(cur.c && cur.j) showResult();
    };
    [name, skills].forEach(f => f.addEventListener('input', update));
    g.append(card);
  });
}
$('export').onclick = () => copyText(JSON.stringify({data:state.data}));
$('importBtn').onclick = () => { $('importBox').classList.toggle('hidden'); $('importText').focus(); };
$('fileBtn').onclick = () => $('fileIn').click();
$('fileIn').onchange = e => {
  const f = e.target.files[0]; if(!f) return;
  const rd = new FileReader();
  rd.onload = () => { $('importText').value = rd.result; $('importGo').click(); };
  rd.readAsText(f); e.target.value = '';
};
$('importGo').onclick = () => {
  try{
    const v = JSON.parse($('importText').value);
    if(!v.data) throw 0;
    // バックアップに含まれている版だけを置き換える（片方だけのバックアップでも、もう片方は消さない）
    if(v.data['6']) state.data['6'] = v.data['6'];
    if(v.data['7']) state.data['7'] = v.data['7'];
    save(); renderInput(); if(cur.c && cur.j) showResult();
    $('importText').value = ''; $('importBox').classList.add('hidden'); toast('復元しました');
  }catch(err){ toast('復元できませんでした。コピーしたバックアップをそのまま貼り付けてください'); }
};

// ===== 一覧 =====
function renderTable(){
  const g = $('tableGrid'); g.innerHTML = '';
  CATS.forEach((c, i) => {
    g.append(el('div', {class:'card'},
      el('h3', {}, `${i + 1}．${c.name}`),
      el('ol', {}, c.jobs.map(j => el('li', {}, j[0], el('span', {}, `　→ ${LABELS[j[1]]}`))))));
  });
}

const _renderInput = renderInput;
renderInput = function(){ _renderInput(); updateSkillList(); updateWish(); };
if(SHARE_MODE){
  // 共有用：職業技能に関わる画面を出さない
  document.querySelector('[data-tab="input"]').classList.add('hidden');
  $('wishPanel').classList.add('hidden');
  $('toInput').classList.add('hidden');
  document.querySelector('h1').textContent = 'CoC職業ダイス（共有用）';
}
renderInput(); renderTable(); renderHistory();
</script>
