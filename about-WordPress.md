# Lig's WordPress Tips

## 概要

下記の目標を達するため、全案件を通して参考になりえるドキュメント、ソースコードを蓄積する。

1. 開発工数の削減
2. WordPress開発に対するチームのレベル平準化
3. 開発時のナレッジの共有
4. 運用コストの削減のため属人的独自実装の排除

## 規約

* ソースコードはWordpressのコーディング規約に準ずること。  
  もしこれを外れる場合、ユニットチームで吟味し、承認を得ること。
  [PHP コーディング規約](https://wpdocs.osdn.jp/PHP_%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E8%A6%8F%E7%B4%84)
* 関数は可能な限り疎結合を意識し、他ライブラリや関数への依存を避けた構成とすること。  
  もし依存を避けられない場合は、その旨を記載すること。
* 基本的に機能はプラグインとして管理する方針とする。  
  機能が一定量ある場合はプラグイン化できないか検討すること。
* プラグインの説明は各プラグインにREADMEを作成して記載すること。
* READMEには使用者が必要事項を検索できるよう配慮した、可能な限り正式名称を盛り込むこと。
* 更新時には必ずmasterからfeatureブランチを切り、masterへのプルリクをチーム全員に投げる。  
  二人以上の承認を得られた後マージすること。
* 使用の際は先人達に感謝し、問題がでた場合は改善、プルリク、共有のサイクルに務めること。

## functions

### themes/sampletheme/functions/basis.php

WordPressを構築するにあたって基本的な設定

#### lig_wp_hide_admin_bar

* Description:
  - adminbarを非表示にする
* WP Version: xxx

#### lig_wp_remove_redirect_guess_404_permalink

* Description:
  - 後方一致リダイレクトを切る
* WP Version: 4.7.2, 4.7.3

### themes/sampletheme/functions/admin.php

管理画面においての表示や投稿制御

#### lig_wp_add_featured_image_instruction

* Description:
  - 記事投稿時、アイキャッチの説明を追加、変更する。
* WP Version: 4.7.2, xxx

#### lig_wp_change_title_placeholder

* Description:
  - タイトルのプレースホルダを変更する。
* WP Version: xxx

#### lig_wp_remove_default_screen_metaboxes

* Description:
  - 不要なメタボックスを非表示にする。
* WP Version: xxx

#### lig_wp_allow_iframe_tag

* Description:
  - 投稿においてiframeを使用可能にする
  - WPデフォルトではiframeは編集以上の権限でしか使えない
* WP Version: xxx

#### lig_wp_remove_previewbutton_css_custom

* Description:
  - 投稿画面のプレビューを非表示にする
* WP Version: xxx

#### lig_wp_remove_permlink_css_custom

* Description:
  - 投稿画面のパーマリンクを非表示にする
* WP Version: xxx

#### lig_wp_alert_empty_title

* Description:
  - タイトル未入力の場合、alertを表示する
* WP Version: xxx

#### lig_wp_alert_unselected_category

* Description:
  - カテゴリが入力されていない場合、alertを表示する
* WP Version: xxx

#### lig_wp_change_select_tax_to_radio

* Description:
  - タクソノミーを択一式にする
* WP Version: xxx

#### lig_wp_delete_link_inserting_media

* Description:
  - メディアからの画像挿入時にリンクを削除する
* WP Version: xxx

#### lig_wp_remove_menus

* Description:
  - 不要なメニューを非表示にする。
* WP Version: xxx

#### lig_wp_change_admin_css

* Description:
  - ログイン画面のスタイルシートを変更する
* WP Version: xxx

#### lig_wp_custom_admin_footer

* Description:
  - 管理画面のフッター表示を変更する
* WP Version: xxx

#### lig_wp_replace_hello_text

* Description:
  - ログインメッセージを変更する
* WP Version: xxx

#### remove_wordpress_seo_menu

* Description:
  - WordPressSEOのプラグインメニューを非表示にする
* WP Version: xxx

#### remove_indexpage_view_link

* Description:
  - 投稿一覧画面で表示タグを非表示にする
* WP Version: xxx

#### remove_category_view_link

* Description:
  - カテゴリ一覧で表示リンクを非表示にする
* WP Version: xxx

#### remove_tag_view_link

* Description:
  - カテゴリ一覧で説明を非表示にする
* WP Version: xxx



## テンプレート

### functions用テンプレート

```
#### create_great_tags

* Dependencies: # 省略可
  - create_great_factors
  - plugin: lig_spesial_features
* Description:
  - 素敵なタグを取得します
* WP Version: 4.7.2, xxx
```


