# コーディング規約
- コンポーネントごとにコメントを入力する
- 例)
```html
<body>
  <!-- ナビゲーションバー -->
  <nav class="navbar navbar-expand-sm navbar-dark bg-dark mt-3 mb-3">
  </nav>
</body>
```

## 作業上の注意点
* 自分が作業している場所はこのページの項目を更新して他管理者と被っていないことを確認、アピールする。
example
```html
<!-- ナビゲーションバー -->
<nav id="navbar_items" class="navbar navbar-expand-md navbar-dark sticky-top"></nav>
```
## 作業割当
 * モス作業場所
   - [x] ナビバー
   - [x] メインビジュアル
   - [ ] トップページ以外でナビバーを非透明にする
   - [ ] リンクページ作成
 * Val作業場所
   * reloadhistory.html

## 完全保存版scssの導入手順
1. rubyをINSTALL ( [ダウンロードリンク](https://github.com/oneclick/rubyinstaller2/releases/download/RubyInstaller-2.6.5-1/rubyinstaller-2.6.5-1-x64.exe) )
1. scssをINSTALL  `$ gem install sass`
1. cd でカレントディレクトリをvalab に移動
1. `sass --watch scss:css`  で自動コンパイルを起動
* ※コーディング作業時は必ず自動コンパイル状態にする