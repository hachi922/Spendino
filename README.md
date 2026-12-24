# Spendino（スペンディーノ）

家計簿アプリ。GitHub Pagesで公開し、Googleログインでスマホとパソコンを同期して使います。

## 使い方

1. ページを開いて、Google公式ボタンでログイン
2. タブは 固定費 / 小遣い / 口座 / クレカ / 資産 / 設定
3. ホーム画面に追加するとアプリのように開けます

- 小遣い = 代表口座の残高 − 当期間の未払い固定費 − 残高更新日時より後に使った分
- 期間は給料日の基準日（設定タブ、初期値25日）から次の給料日の前日まで
- 財布ブロックは小遣いタブの中（初期は折りたたみ）。固定費は財布からは引きません
- クレカは暦月集計。投信積立分は消費分と分けて表示します
- 常にダーク表示。文字は小さくせず、スマホで崩れないレイアウトです

## データとプライバシー

- 家計データはこのリポジトリには一切含まれません（コードのみ）
- データはログインした本人のFirestore `users/{uid}/spendino/state` に1ドキュメントで保存され、
  リアルタイム同期します（競合時は後勝ち）
- Firebaseのweb設定（apiKey等）は公開前提の識別子で、秘密情報ではありません。
  アクセス制御はFirestoreのセキュリティルール側で行います

Firestoreルールは、本人の `users/{uid}` 配下だけ読み書きできる形にしてください。例：

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

## JSONの取り込み・書き出し

設定タブ（右上の⚙️）から行えます。

- 取り込み：Space版Spendinoの書き出しJSONと、このアプリの書き出しJSONの両方に対応。
  フィールド名のゆれ（name/title、balance/amount、paid/isPaid など）を吸収します。
  「置き換え」（復元用）と「マージ」（重複を自動スキップして追加）を選べます
- 書き出し：`{app:"spendino", settings, accounts, fixedCosts, pocketItems, wallet,
  cardUsages, transactions, assets}` の形で保存します。Space版へ戻す控えにも使えます

楽天カード確定版メールからの明細取り込みはこの版にはありません。
Space版へ取り込んだあと、JSONでこちらへ移してください（クレカタブに最終取り込み日を表示します）。

## 構成

- `index.html` … アプリ本体（単一ファイル）
- `manifest.webmanifest` / `icon.svg` … ホーム画面追加用
- `.nojekyll` … GitHub Pages用
