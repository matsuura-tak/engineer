# 元のスキルと、写すときに変えた所

- 元：https://github.com/AvdLee/SwiftUI-Agent-Skill（v5.3.0、MIT、作者 Antoine van der Lee）
- 写したコミット：62bd760f005093d1e2e4de5db156e456a5f96400（2026-12-01 に中身を読んで確かめた）
- 写したもの：skills/swiftui-expert-skill/SKILL.md と references/ の文章だけ。LICENSE を同じフォルダに置いた。
- 外したもの：scripts/（Instruments の記録と解析の Python。Mac の xctrace を動かす）、references/trace-analysis.md と trace-recording.md、SKILL.md の Instruments の手順2つ、assets/、agents/、プラグインの設定。キットの中で実行するものを持たないため。
- 足したもの：frontmatter の user-invocable: false と disable-model-invocation: true。一覧に出さず（常時のトークンは0）、ios-engineer と reviewer が手引きから Read で開く。
- 優先の順：アプリの ADR と design/ の仕様、craft-ios-engineer が先。このスキルは SDK 27 までを扱うので、最低の iOS より新しい API は #available で分ける。
- 更新するとき：元の差分を読んでから、このファイルのコミットを書き換え、キットの版を上げる。自動では更新しない。
