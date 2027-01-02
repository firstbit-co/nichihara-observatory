# 10. 引き継ぎ(チーム・Claude・Codex 向け)

日原天文台のホームページの記載を、チームの誰でも直せるようにするための手順。

- サイト: https://nichihara-obs.firstbit-inc.com/
  - **正式公開の前。** URL を知っている人は見られるが、検索には載せない設定(`PUBLIC_ALLOW_INDEX=false`)にしている。新田さんの指示があるまで変えない。
  - ドメインは GitHub の Settings → Pages で設定している。`firstbit-inc.com` 本体は公式サイト(`firstbit-corporate`)が使う。
- 規約: [`AGENTS.md`](../AGENTS.md)(Claude と Codex も同じものを読む)
- 文言のきまり: [`07-copy-rules.md`](07-copy-rules.md)

## どこを直すか

| 直したい記載 | 直す場所 | GitHub |
| --- | --- | --- |
| お知らせ・イベント・臨時休館の案内 | Google スプレッドシート([`09-sheet.md`](09-sheet.md)) | 不要 |
| 予定 | 施設の Google カレンダー | 不要 |
| 料金・開館時間・休館日・住所・電話 | `src/data/facility.ts` | 必要 |
| 年表 | `src/data/facility.ts` の `HISTORY` | 必要 |
| 歴史・望遠鏡・よくある質問の文章、出典 | `src/pages/about.astro` | 必要 |
| 施設(科学館・天文資料館)の文章 | `src/data/facility.ts` の `PARK_FACILITIES` | 必要 |
| トップの文章 | `src/pages/index.astro` と `docs/copy/home-main.html` の両方 | 必要 |
| 英語・フランス語 | `src/data/i18n.ts` | 必要 |
| 利用案内・アクセス・宿泊・津和野観光 | `src/pages/` の `guide` `access` `sorabe` `around`(各 `.astro`) | 必要 |

## 直してから公開するまで

1. Claude に下の「頼み方の例」のように頼む。Claude がブランチと PR を作る。
2. Codex が PR をレビューする(自動レビューを設定していなければ、PR に `@codex review` と書く)。
3. 人が、文章と出典を読んで確認する。**事実が正しいかの最終確認は、AI ではなく人が行う。**
4. main にマージする。数分で公開サイトに反映される。
5. 公開サイトを開いて確かめる。反映されないときは、GitHub の Actions で「Deploy」に×が付いていないか見る。

戻したいときは、マージした PR の「Revert」から戻す PR を作り、マージする。

## 頼み方の例

> `firstbit-co/nichihara-observatory` の「天文台について」のページで、歴史の文章に次の内容を足して PR を作って。
> 内容:(書きたいこと) 出典:(資料名・ページ・URL)
> AGENTS.md の決まりに従い、出典で確認できないことは書かないで。

## 歴史を書き足すとき

- 出来事ごとに、年(わかれば月日)・内容・出典(資料名、発行者、ページ)をそろえる。
- 出典は、町の広報や町史、日本公開天文台協会、国立天文台などを優先する。観光サイトだけを根拠にしない。
- 裏付けがまだのものは `HISTORY` に `verified: false` で入れる。公開サイトには出ず、開発サーバーでだけ「要確認」付きで見える。
- 関係者から聞いた話は、話した人の役割と聞いた日を PR に書き、資料で裏付けてから公開する。
- 使わない表現(「日本初」など)は [`07-copy-rules.md`](07-copy-rules.md) を見る。

## 残っている作業(2026-12-27 時点)

- 年表の2008年「天の川賞」: 環境省の資料での確認が必要(今は非公開)
- 開台の日付: 確定するまで「1985年8月」と書く
- 住所(806-1 と 801-8)、郵便番号、公開するメールアドレスの確認
- 「写真」「学習資料」「友の会」のページの中身(今は「準備中」)
- プライバシーポリシーの正式な文面
- 歴史を詳しく伝える物語ページ(未作成)

施設に確認する項目の一覧は [`04-content-inventory.md`](04-content-inventory.md)。
