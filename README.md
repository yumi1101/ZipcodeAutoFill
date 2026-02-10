# ZipcodeAutoFill - 郵便番号から住所を自動入力するコンポーネント

Salesforce Lightning Web Component（LWC）を使用した、郵便番号から住所を自動入力するコンポーネントです。

## 概要

**ZipcodeAutoFill** は、郵便番号を入力することで、該当する住所（都道府県、市区町村、町域）を自動入力するコンポーネントです。
- 外部 API（ZipCloud）から住所情報を取得
- 複数の候補がある場合は combobox で選択可能
- 半角数字 7 桁で自動検索（デバウンス処理あり）
- Salesforce Lightning Platform に完全統合

## 主な機能

### ZipcodeLookupService（Apex）
- **`lookup(zipcode)`** 
  - 郵便番号から住所情報を取得
  - ZipCloud API（公開 API）を使用
  - 複数候補対応

### zipcodeAutoFill（LWC コンポーネント）
- 郵便番号入力フィールド（format 自動サポート）
- 候補の combobox 表示
- 住所フィールド（都道府県、市区町村、町域）の自動入力
- 丁目以降の手動入力フィールド
- エラーハンドリング（Toast 通知）
- Debounce 処理（400ms）

## ファイル構成

```
force-app/main/default/
├── classes/
│   ├── ZipcodeLookupService.cls              # Apex サービスクラス
│   └── ZipcodeLookupService.cls-meta.xml
└── lwc/
    └── zipcodeAutoFill/
        ├── zipcodeAutoFill.js                # コンポーネント JavaScript
        ├── zipcodeAutoFill.html              # テンプレート
        ├── zipcodeAutoFill.js-meta.xml
        └── __tests__/
            └── zipcodeAutoFill.test.js       # ユニットテスト
```

## インストール

### 前提条件
- Salesforce 組織へのアクセス権
- Salesforce CLI がインストール済み

### デプロイ手順

```bash
# リポジトリをクローン
git clone https://github.com/yumi1101/ZipcodeAutoFill.git
cd ZipcodeAutoFill

# Salesforce 組織を認可
sfdx auth:web:login -a ZipcodeAutoFill-org

# メタデータをデプロイ
sfdx force:source:deploy -p force-app -u ZipcodeAutoFill-org
```

## 使用例

### LWC コンポーネントとして Lightning ページに追加

1. Lightning App Builder で対象ページを開く
2. コンポーネントを追加 → 「zipcodeAutoFill」を検索・選択
3. ページを保存・公開

### カスタムイベント `addresschange` の受け取り

```html
<c-zipcode-auto-fill onaddresschange={handleAddressChange}></c-zipcode-auto-fill>
```

```javascript
handleAddressChange(event) {
    const detail = event.detail;
    console.log('郵便番号:', detail.postal);
    console.log('都道府県:', detail.prefecture);
    console.log('市区町村:', detail.city);
    console.log('町域:', detail.town);
    console.log('完全住所:', detail.full);
}
```

## API 仕様

### ZipcodeLookupService.lookup()

**パラメータ:**
- `zipcode` (String): 郵便番号（ハイフンあり・なし両対応）

**戻り値 (List<AddressDTO>):**
- `zipcode`: 郵便番号
- `prefecture`: 都道府県名
- `city`: 市区町村名
- `town`: 町域名
- `full`: 完全住所文字列

**エラーハンドリング:**
- 郵便番号未入力 → `AuraHandledException: 郵便番号が空です。`
- 7 桁以外 → `AuraHandledException: 郵便番号は7桁で入力してください。`
- API エラー → `AuraHandledException: 外部APIエラー`

### zipcodeAutoFill コンポーネント発火イベント

**イベント名:** `addresschange`

**イベント詳細:**
```javascript
{
    postal: '1234567',           // 数値のみ
    prefecture: '東京都',         // 都道府県
    city: '千代田区',            // 市区町村
    town: '丸の内',              // 町域
    street: '',                  // 丁目以降（手動入力）
    full: '東京都千代田区丸の内'  // 完全住所
}
```

## 処理フロー

1. ユーザーが郵便番号を入力
2. 400ms デバウンス後、7 桁判定で自動検索
3. Apex の `lookup` メソッドを呼び出し
4. ZipCloud API から住所情報を取得
5. 複数候補の場合は combobox 表示、単一候補は即自動入力
6. ユーザーが候補を選択 → 住所フィールドに反映
7. 丁目・番地・建物名は手動入力（optional）
8. 値変更時に親コンポーネントへ `addresschange` イベント発火

## テスト

### ユニットテスト実行

```bash
sfdx force:apex:test:run -u ZipcodeAutoFill-org -c -r json
```

## 開発

### ローカルでの開発環境構築

```bash
# 開発環境を初期化
sfdx force:org:create -s -f config/project-scratch-def.json -a scratch-org

# コンポーネントをデプロイ
sfdx force:source:push -u scratch-org
```

## トラブルシューティング

### "見つかりませんでした" メッセージが表示される場合
- ZipCloud が当該郵便番号をサポートしていない可能性があります
- 郵便番号が正しく入力されているか確認してください

### 複数候補が表示されるが、選択後に反映されない
- combobox の `onchange` イベントが正しく動作しているか確認
- ブラウザのコンソールでエラーを確認

## ライセンス

MIT License

## 作成者

yumi1101

## 関連プロジェクト

- [yumiProject](https://github.com/yumi1101/LWCworking) — 親プロジェクト
