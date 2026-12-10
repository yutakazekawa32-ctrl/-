# 星々のあいだで生きる

崩壊：スターレイルの世界を舞台にした、人生選択型の二次創作Webゲームです。HTML / CSS / JavaScript / JSONだけで動作し、ゲーム進行はブラウザのLocalStorageに保存されます。

## 起動方法

### ローカルで起動する場合

`index.html` を直接開くのではなく、フォルダをHTTPサーバー経由で開いてください（JSONデータを `fetch()` で読み込むためです）。

```bash
cd starrail_life_sim
python -m http.server 8000
```

ブラウザで `http://localhost:8000` を開きます。

### Webに公開する場合（GitHub Pagesの例）

1. GitHubで空のリポジトリを作ります。
2. このフォルダ内の `index.html`、`styles.css`、`app.js`、`data/`、`assets/` をリポジトリの一番上の階層にアップロードします。
3. リポジトリの **Settings → Pages** を開き、Build and deploymentを **Deploy from a branch**、Branchを `main`、Folderを `/ (root)` にして保存します。
4. 公開URLを開きます。初回の公開には少し時間がかかる場合があります。

スマートフォンでも公開URLからそのままプレイできます。セーブはプレイしたブラウザ内に保存されるため、別端末へ移すときは設定画面の「人生データを書き出す」と「読み込む」を利用してください。

## ファイル構成

```text
starrail_life_sim/
├── index.html          # 画面の土台
├── styles.css          # PC・スマートフォン向けデザイン
├── app.js              # ゲームエンジン・画面遷移・セーブ
├── data/
│   ├── world.json      # 惑星、出生、能力、組織、人物、運命など
│   └── events.json     # 出来事と選択肢のデータ
└── assets/             # 差し替え用画像・音声の配置場所
```

## ゲーム内容

- ランダム出生：惑星、地域、家庭環境、家族構成、経済状況、社会的身分、出生背景、初期能力を生成。
- 人生進行：選択肢に設定された日・週・月・年単位の時間を加算し、年齢段階に応じたイベントを抽選。
- 条件判定：年齢、現在地、出生地、能力、職業、所属、人間関係、フラグ、過去の選択、運命傾向、世界状態を判定。
- イベント：一度だけ発生するイベント、再発生するイベント、選択後に直接つながるイベント、将来の年齢で予約されるイベントに対応。
- 人物：一般NPCは必要に応じて生成。登録済みキャラクターは登録された惑星・年齢条件に合う場面で登場。
- 組織：加入、階級、脱退、信頼値、組織間の協力・敵対関係を管理。
- 惑星移動：現在地・移動履歴・エンディングの居住地に反映。
- 運命傾向：行動に応じて壊滅、存護、巡狩、知恵、調和、虚無、豊穣、愉悦、記憶への傾向値が変化。
- エンディング：年齢、功績、人間関係、職業、所属、移動、運命傾向などをまとめて文章を生成。
- セーブ：選択ごとに自動保存。手動保存、直前バックアップからの復元、JSON書き出し・読み込みに対応。

## イベントデータの追加

イベントは `data/events.json` の `events` 配列に追加します。基本形は次のとおりです。

```json
{
  "id": "sample_event",
  "title": "新しい出来事",
  "category": "daily",
  "location": "{{region}}",
  "characters": [],
  "conditions": {
    "age": { "min": 18, "max": 60 },
    "stats": { "curiosity": { "min": 30 } },
    "flags": { "sample_flag": true }
  },
  "availability": {
    "mode": "once",
    "priority": 1
  },
  "text": "ここに出来事の文章を書きます。",
  "choices": [
    {
      "id": "sample_choice",
      "text": "選択肢の文章",
      "time_cost": { "months": 6 },
      "requirements": { "professionIn": ["研究補助員"] },
      "effects": {
        "stats": { "intellect": 3 },
        "destiny": { "erudition": 2 },
        "flags": { "sample_flag": true },
        "achievements": ["新しい功績"]
      }
    }
  ]
}
```

### 主な条件フィールド

- `age: {min, max}`：年齢（年単位）
- `locationIn` / `locationNotIn`：現在の惑星
- `regionIn`：現在の地域
- `professionIn` / `professionNotIn`：職業
- `factionsAny` / `factionIn` / `factionNotIn`：所属
- `stats` / `destiny` / `relationships`：各数値の最小値・最大値
- `birth.planetIn` / `birth.economyIn` / `birth.economyNotIn` / `birth.tagsAny`：出生条件
- `flags` / `flagsNot`：フラグ
- `history.includesEvent` / `history.notIncludesEvent` / `history.includesChoice` / `history.notIncludesChoice`：過去の履歴
- `worldState`：世界状態の数値または値
- `eventSeen` / `eventNotSeen`：イベント発生履歴

### availability

- `mode: "once"`：一度だけ発生
- `mode: "repeat"`：再発生可能
- `minIntervalDays`：前回発生から再発生までに必要な日数
- `maxRepeats`：再発生の最大回数
- `weight`：候補抽選時の重み
- `priority`：優先度補正
- `requiresUnlock: true` をイベント直下に指定すると、`effects.unlockEvents` で解放されるまで候補になりません。

### 選択肢の時間と効果

`time_cost` は `days`、`weeks`、`months`、`years`、`hours` を組み合わせて指定できます。

`effects` で利用できる主な項目：

- `stats`、`money`、`profession`、`destiny`
- `relationships`：NPC IDごとに `{ "delta": 5, "note": "関係の変化" }`
- `factions`：`join`、`leave`、`leaveCurrent`、`rank`、`hostileWith`、`cooperateWith`
- `factionRelations`：組織IDごとに `"hostile"`、`"cooperative"`、`"neutral"`
- `location`：`{ "planet": "惑星名", "region": "地域名" }`
- `flags`、`worldState`、`achievements`、`meetCharacters`
- `reserveEvent`：`{ "eventId": "event_id", "afterDays": 3650 }` の形式で将来イベントを予約
- `unlockEvents`：イベントID配列でイベントを解放
- 選択肢直下の `next_event`：選択直後に指定イベントへ遷移

同じイベントを繰り返す場合、選択肢は通常再利用できます。`once: true` または `maxUses` を指定すると、その選択肢の再利用を制限できます。

## 惑星・人物・組織の追加

- 惑星と出生地域：`world.json` の `birthplaces` に追加。`planet`、`regions`、`families`、`origins`、`tags`、`birthWeight` を設定します。
- NPC・原作キャラクター：`npcs` に `id`、`name`、`kind`、`planets`、`ageMin`、`ageMax`、`affiliation` などを追加し、イベントの `characters` からIDを参照します。
- 組織：`factions` に `id`、`name`、`type`、`description`、`ranks` を追加します。
- 運命傾向：`paths` に追加できます。ゲーム内の傾向は「運命そのもの」ではなく、プレイヤーの生き方の傾向値として扱います。

## 背景・BGM・効果音の差し替え

`assets/` に素材を置き、`world.json` の `assets` に相対パスを記入します。空文字の項目は素材なしで動作します。

- `assets.backgrounds.default`：共通背景
- `assets.backgrounds.space`：宇宙・ステーション系
- `assets.backgrounds.belobog`：ヤリーロ-VI
- `assets.backgrounds.xianzhou`：仙舟「羅浮」
- `assets.backgrounds.penacony`：ピノコニー
- `assets.audio.bgm`：BGM（ループ再生）
- `assets.audio.event`：イベント表示音
- `assets.audio.choice`：選択音
- `assets.audio.ending`：エンディング音

画像はWeb向けの軽量なWebP/JPEG、音声はMP3/OGGなどのブラウザ対応形式を推奨します。BGMは最初の操作後に再生されます。

## 注意

本作はファンメイドの非公式二次創作です。崩壊：スターレイルの公式作品・公式サービスではありません。公開する場合は、各素材・キャラクター・作品名などの権利や二次創作ガイドラインを確認してください。
