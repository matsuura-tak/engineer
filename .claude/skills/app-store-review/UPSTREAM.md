# 元のスキルと、写すときに変えた所

- 元：https://github.com/safaiyeh/app-store-review-skill（v1.5.0、MIT。2026年10月16日のガイドライン更新まで）
- 写したコミット：7197cff003728b660542b37d6b6d0167fe2ec1ed（2026-12-01 に中身を読んで確かめた）
- 写したもの：ルートの SKILL.md と rules/ の文章だけ。LICENSE を同じフォルダに置いた。実行するコードはもともとない。
- 外したもの：SKILL.md の「Reporting Skill Issues (Feedback)」の節。gh の issue の作成で作者のリポジトリに報告を送る手順で、利用者が指摘を聞き流したことも報告の理由に数えるため。ほかに skills/、agents/、プラグインの設定。
- 足したもの：frontmatter の user-invocable: false と disable-model-invocation: true。一覧に出さず、reviewer が G5 で Read で開く。
- 優先の順：審査の判定は、毎回 Apple のガイドラインのページを開いて引用する（craft-reviewer の決まり）。このスキルは見落とし探しの表として使い、引用の代わりにしない。
- 更新するとき：元の差分を読んでから、このファイルのコミットを書き換え、キットの版を上げる。自動では更新しない。
