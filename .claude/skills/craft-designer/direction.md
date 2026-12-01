# アートディレクション（design/direction.md）の作り方

SKILL.md の 2 の 4 で、design/direction.md がないとき、または指示書が「方向を作り直す」と言うときに読む。
魅力の素は「意図」で、意図は Takuma が持つ。designer は選べる形の3案を出し、自分では決めない。
型は docs/templates/design-direction.md。

## 1. 手順
1. 読む：app.json の idea、docs/prd/product.md、今ある design/ のトークンと画面、design/direction.md の「5 Takuma の好みの記録」（あれば）。
2. 狙う気持ちを決める：ひとこと（場所や時間の比喩がよい。例「夕暮れの古書店」）と形容詞3つ。語ごとに「意味しないこと」を書く（「静か」は「地味」を意味しない、など）。
3. 3案を作る：書体、色の温度、密度、動きのうち2つ以上を変える。3案とも同じ「無難な中間」に寄ったら作り直す。
   - 参考は、アプリ、本、雑誌、場所、映画などから案ごとに2つ以上。URL と確認日を付ける。見ていないものは書かない。
   - 案ごとに「いちばんの弱み」を正直に書く。
4. 推す案を1つ選び、理由を報告に書く。ただし選ぶのは Takuma（approvals が final なら指揮役が推す案を委任で選ぶ）。
5. Takuma が選んだら、3 の「選んだ方向」を埋め、トークン（色、文字）に落とす。

## 2. 決めること
- 書体：2つまで。iOS は OS に入っている書体（ヒラギノ明朝 ProN、ヒラギノ角ゴシック、New York など）を先に使う。外の書体は contracts/dependencies.md に足す話になるので tech-lead に上げる。どちらも Dynamic Type に合わせる（Font.custom の relativeTo か、システムの文字スタイルに書体を指定）。
- 色：主役の色1つと差し色1つ。システムの既定の青をそのまま使うのは「決めていない」と同じ。ダークモードは明るさを反転するのでなく、暗い所で同じ気持ちになる値を設計する。
- 見せ場の動き：1〜2個だけ。そのアプリでいちばん意味のある操作に置く（読書ならページをめくる、本を閉じる）。ばねを使い、ほかの所の動きは控えめにする。「視差効果を減らす」のときは、動きをフェードか即時に替える。
- 小さな喜びの瞬間：1つ。仕事を終えたとき（章を読み終えた、など）に置き、操作の邪魔をしない。
- そろえる所：ウィジェット、Live Activity、App Store の画像、サイトにも同じ書体と色と形を使う。

## 3. AI っぽい既定の見た目（やらないこと）
AI は多数派の無難なデザインに寄る（Anthropic の frontend-design の観察）。次は理由がない限り使わない。
- 紫や青のグラデーション、白地に紫、意味のないぼかし
- どの要素にも同じ影、どこにでも同じ角丸
- 角丸の四角にアイコンを並べただけの画面、同じ形のカードの繰り返し
- 並び順でもないのに付ける 01、02、03
- すべての区切りでふわっと浮き上がる動き、控えめすぎて何も起きない動き
- 大胆さを全部に散らすこと。大胆さは1か所に集める

## 4. Takuma の好みの記録
- Takuma が画面に感想を出したら（関門の結果、/fix の依頼、会話の中）、指示書にその言葉があれば direction.md の 5 に日付と言葉のまま足し、「次からのルール」を1行で書く。
- 一般にも通じるルール（どのアプリでも効く好み）は、報告の「未解決」に「キットに上げる候補」として書く。指揮役が /retro で扱う。

## 5. 参考
- Anthropic「Improving frontend design through skills」：https://claude.com/blog/improving-frontend-design-through-skills
- Anthropic frontend-design：https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md
- Emil Kowalski「Agents with taste」：https://emilkowal.ski/ui/agents-with-taste
- Don Norman「Emotional Design」の3段階：https://jnd.org/emotional-design/
- Apple Design Awards：https://developer.apple.com/design/awards/
