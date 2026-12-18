# BUZZBAIT 公式HP（corporate-buzzbait）

## 公開
- 公開URL: https://buzzbait.co.jp/ （www は middleware で apex へ 301）
- 公開方法: Cloudflare Pages（GitHub連携。push すると自動で本番反映）
- 公開ブランチ: `claude/deploy-static-website-VEdvS`（= 既定ブランチ。push = 本番公開）

## 構成（ビルドなしの静的HTML）
| パス | 役割 |
|---|---|
| index.html / styles.css | トップページ（実績・事業内容） |
| sdgs/ | j-milk 消費拡大活動ページ |
| privacy/ | プライバシーポリシー |
| 404.html | エラーページ |
| water.js / cursor.js | 水アニメーション・カスタムカーソル（全ページ共通） |
| assets/ | ロゴ・OG画像・背景WebP・自前フォント（fonts/） |
| _headers | セキュリティヘッダー・フォントのキャッシュ |
| functions/_middleware.js | www→apex 301、tools/ functions/ README.md CLAUDE.md 等を404 |
| tools/ | フォント再生成スクリプト（公開しない） |
| sitemap.xml / robots.txt | SEO用 |

## 注意点
- ページの文字を変えたら `python3 tools/build-fonts.py` でフォントを作り直す（自前サブセットのため、新しい文字が豆腐になる）
- ページを追加したら sitemap.xml・build-fonts.py の PAGES・collect-glyphs.cjs の PAGES に追記
- リポジトリ直下のファイルはそのまま公開される。公開したくないものは middleware の LEGACY 正規表現に追加
- 実績リンク: アフターピル薬局マップ = afterpill-map.com（.jp は別サイトなので誤用注意）
