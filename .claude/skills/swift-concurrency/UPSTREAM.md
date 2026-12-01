# 元のスキルと、写すときに変えた所

- 元：https://github.com/AvdLee/Swift-Concurrency-Agent-Skill（MIT、作者 Antoine van der Lee）
- 写したコミット：3b1580d8398e0b5408b3bf0bada0e941a1cfc642（2026-12-01 に中身を読んで確かめた）
- 写したもの：skills/swift-concurrency/SKILL.md と references/ の文章だけ。LICENSE を同じフォルダに置いた。スクリプト、フック、外への通信はもともとない。
- 外したもの：assets/、agents/、プラグインの設定。
- 足したもの：frontmatter の user-invocable: false と disable-model-invocation: true。一覧に出さず、ios-engineer と reviewer が手引きから Read で開く。
- 注意：参考の中に作者の講座（swiftconcurrencycourse.com）へのリンクが多い。開かなくても手順は足りる。
- 優先の順：アプリの ADR と craft-ios-engineer が先（Default Actor Isolation、警告0件、黙らせる書き方の検査）。
- 更新するとき：元の差分を読んでから、このファイルのコミットを書き換え、キットの版を上げる。自動では更新しない。
