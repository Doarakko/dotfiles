---
name: pr-create
description: 新規ブランチ作成からPR作成までを一連で実行する
when_to_use: PR・プルリクエストの作成を依頼されたとき、変更をPRにまとめるとき、`gh pr create`を実行しようとしたときに使用
argument-hint: [--from-main]
allowed-tools: Skill, Read, Write, Edit, Bash(git add *), Bash(git commit *), Bash(git push *), Bash(git status *), Bash(git diff *), Bash(git log *), Bash(git branch *), Bash(git stash *), Bash(git checkout *), Bash(git rev-parse *), Bash(git ls-files *), Bash(git hash-object *), Bash(gh pr create *), Bash(gh pr edit *), Bash(gh pr view *), Bash(gh repo view *), Bash(gh pr comment *), Bash(gh auth refresh *), Bash(gh --version*), Bash(cat *), Bash(ls *), Bash(find *), Bash(mkdir *), Bash(echo *), Bash(printf *), Bash(basename *), Bash(tr *), Bash(test *), Bash(curl -s -o /dev/null *), Bash(playwright-cli *)
---

# PR作成ワークフロー

新規ブランチ作成からPR作成までを一連で実行する。

## 使用方法
```
/pr-create [--from-main]
```
- `--from-main`: メインブランチから新規ブランチ作成
- 省略時: 現在のブランチから新規ブランチ作成

## 現在の状態（自動取得）
- ブランチ: !`git branch --show-current`
- ステータス: !`git status --short`
- 差分統計: !`git diff --stat`

## オプション
指定されたオプション: $ARGUMENTS（省略時は現在のブランチから作成）

## 重要ルール
**既存ブランチには絶対にpushしない。必ず新規ブランチを作成する。**

## 手順
1. 新規ブランチ作成（Conventional Branch形式）
   - 例: `feature/admin-user-role-edit-invite-form`
2. 上記の自動取得データを元に変更確認
3. コミットする前に、組み込みの`simplify`スキルで変更を整理する
   - 再利用・簡潔化・効率・抽象度を見て修正まで適用する組み込みのスキル。バグは見ない（https://code.claude.com/docs/en/commands.md ）。v2.1.328で`/code-review`がバグと規約違反だけを報告するようになり、整理はこちらへ分かれた（https://code.claude.com/docs/en/changelog ）
   - 公式のコミット前の案内が`simplify`の実行を促すのは、enterprise・personal・projectなどに置いた同名のスキルだけで、組み込みの`simplify`は対象外（https://code.claude.com/docs/en/skills.md の「Run your checks before each commit」）。何もしなければ組み込みの`simplify`はコミット前に走らないため、手順として明示的に呼ぶ
   - 次のどれかに当たれば飛ばし、飛ばした理由を報告する
     - 未コミットの変更が無い（コミット済みの分は対象にしない）
     - 変更がドキュメントとテストだけ。公式が同名のスキル向けに設けている除外に合わせる（同じ節）。スキル・エージェントの定義のようにClaude Codeが実行するMarkdownはコードとして扱う
   - 呼ぶ前に、変更ファイルの一覧とそれぞれの内容のハッシュを控える
     - 一覧: `git diff HEAD --name-only`と`git ls-files --others --exclude-standard --full-name -- :/`。最初のコミットが無いリポジトリでは`git diff --cached --name-only`と`git diff --name-only`を両方取る
       - どれもリポジトリのルート基準のパスで揃える。`git ls-files`は`--full-name`が無いと現在地基準で出し、`-- :/`が無いと現在地より下しか出さないため、サブディレクトリで起動したセッションでは基準が混ざり、外側の未追跡ファイルが抜ける（https://git-scm.com/docs/git-ls-files#Documentation/git-ls-files.txt---full-name ）
       - gitは日本語などを含むパスを`"`で囲んだ8進表記で出す（`core.quotePath`の既定。https://git-scm.com/docs/git-config#Documentation/git-config.txt-corequotePath ）。呼ぶ前の控えと呼んだ後の取り直しのどちらかに`"`で始まるパスが1つでもあれば、範囲の特定をやめて未コミットの変更すべてを範囲にする。そのまま渡すとファイルが無いと判定され、書き換えが範囲から落ちる
     - ハッシュ: `git rev-parse --show-toplevel`の結果へルート基準のパスを繋いだ絶対パスで`git hash-object -- <絶対パス>`を取る。「削除」と控えてよいのは、`test -e <絶対パス>`でファイルが無いと確かめたときだけ
       - ファイルが無い以外の理由で失敗したら、控えが取れなかったものとして扱う
   - Skillツールで`simplify`を呼ぶ。途中でユーザーに確認を求めて止まらない
     - 呼べなかった場合は、その旨を報告して手順4へ進む。整理できないことでPR作成を止めない
     - 呼んだ後に失敗した場合は、途中まで書き換えている恐れがあるので、下の取り直しとレビューをそのまま行う
   - 呼んだ後に同じ一覧とハッシュを取り直し、前後で中身が変わったファイル・増えたファイル・消えたファイルを`simplify`が書き換えた範囲とする
     - 範囲が空なら手順4へ進む
     - 控えが取れていない、または比較できなかった場合は、未コミットの変更すべてを範囲にする。黙って範囲を落とすと、その書き換えはレビューされないままコミットされる
   - 範囲を`doarakko-config:code-reviewer`（観点: all、範囲: 上の範囲）でレビューする
     - この後すぐコミットするため、Stop hookのレビューは`simplify`の書き換えに届かない。ここで見ないと誰も見ない
     - Critical・Highの指摘はコミット前に直す。Medium・Lowは直さずに報告へ回す
     - 直したら、直したファイルに絞ってもう一度`doarakko-config:code-reviewer`にかける。直した変更も同じくコミットされてStop hookに届かないため
     - 再レビューは2回までにする。2回目でもCritical・Highが残ったら、残った指摘を報告に書いて手順4へ進む
     - レビューが失敗した場合は、`simplify`の書き換えをレビューできなかった旨を報告して進む
4. コミット分割・作成（Conventional Commits形式）
5. `git push -u origin <branch>` でプッシュ
6. 画面に出る変更を含むなら動作確認の様子を撮る
   - `git diff --name-only <メインブランチ>...HEAD` で変更ファイルを一覧する
   - 次のいずれかに当たるファイルがあれば画面に出る変更とみなす
     - 画面を描画する拡張子: `.tsx` `.jsx` `.vue` `.svelte` `.astro` `.html` `.erb` `.blade.php` `.templ` `.hbs` `.ejs`
     - 見た目を決める拡張子: `.css` `.scss` `.sass` `.less`
     - 画面をまとめる場所: `components` `pages` `views` `templates` `layouts` `screens` `public` `assets` `static` を含むパス
   - 当たらなければこのステップを飛ばす（hookのシェルスクリプト、CI設定、ドキュメント、サーバー内部のロジックなど）
   - 当たる場合は、READMEから動作確認用のURLを読み取り `curl -s -o /dev/null -w "%{http_code}" <URL>` で疎通を確認する
     - 応答が無い、または5xxならスキップし、アプリが起動していないため撮影を省略した旨を報告してPR作成へ進む
     - 疎通したら `doarakko-config:e2e-check` の手順で撮影し、成果物ディレクトリを作る
   - `playwright-cli` が無い、撮影に失敗した、のいずれでもスキップして理由を報告する。ここでユーザーに確認を求めて止まらない
   - アプリのビルドや再起動はしない。動いているものがこのブランチのコードとは限らないため、古い画面が写っていればその旨も報告する
   - 撮影しない・できないと判断した場合は、成果物ディレクトリを空にしてから次へ進む。同じブランチで前に撮ったものが残っていると、PR作成ガードが添付を求めて止める:
     ```bash
     TOP=$(git rev-parse --show-toplevel) && BRANCH=$(git branch --show-current) && [ -n "$BRANCH" ] &&
       find "${CLAUDE_E2E_OUTPUT_ROOT:-/tmp/claude/e2e}/$(basename "$TOP")/$(printf '%s' "$BRANCH" | tr '/' '-')" -maxdepth 1 -type f -delete 2>/dev/null || true
     ```
     一度も撮っていなければディレクトリが無い。それは失敗ではないので終了コードも潰す
     gitが答えられないときは削除しない。パスが潰れると別のブランチの成果物まで消える
7. PRテンプレート確認（`.github/PULL_REQUEST_TEMPLATE.md`等）
   - テンプレートがあればその構成をベースに本文を書く。無ければ変更内容が分かる見出しで書く
   - どちらの場合も、手順8の「レビューの深さの目安」節を「概要」見出しの直後（次の見出しの前）に置く。レビュアーが本文を開いてすぐ、どこまで見るかを判断できるようにするため
     - 「概要」見出しは、テンプレートで変更のあらましを書く見出しを指す（「概要」「変更の概要」「Summary」など）
     - テンプレートに当たる見出しが無い場合と、テンプレートが無い場合は、本文の先頭（帰属表示やAI表記など、手順の外で先頭に置くと決められた行の直後）に置く
     - テンプレートに同じ見出しが既にあれば新しく足さず、その節に記入したうえでこの位置へ移す
   - **AIが書いた文章は全て「AIの下書き」節の `<details>` に畳む。** 開いた状態の本文には、人が書く・選ぶ部分と画像だけを残す
     - 畳む対象: 変更の概要・変更内容・背景・補足・テスト方法など、AIが書き起こした説明文のすべて。テンプレートの見出しに沿って書いた説明も、見出しごと `<details>` の中へ入れる
     - 根拠にした資料のURLは必ず書く。公式ドキュメント・仕様書・Issue・議論・参考にした実装など、変更の理由や判断の根拠にしたものはすべて「AIの下書き」内の「参考資料」見出しにURLで並べる。本文中で根拠に触れる箇所にもリンクを張る
       - 根拠にした資料が無い場合は、見出しを省かず「なし」と書く。黙って省くと、書き忘れと区別できない
     - 畳まない対象: 「レビューの深さの目安」節（固定の文面とチェックだけで、AIの説明文ではない）、手順8の「動作確認」節（画像。こちらは手順8の規則で別に畳む）
     - テンプレートの見出しのうち説明文を書かなかったものは、空のまま畳まずに残す。人が後から書き足す場所になる
     - 「概要」見出しは、AIが書いた概要を「AIの下書き」へ畳んだ後も、空の見出しとして元の位置に残す。人が書き足す場所であり、「レビューの深さの目安」を置く目印になる
     - テンプレートのチェックリスト（「テストを追加した」など）は、AIがチェックを付けても畳まずに残す。人が付け直す場所になる
     - 並び順はテンプレートの空の見出しとチェックリスト（テンプレートの順のまま。ただし「概要」の直後に「レビューの深さの目安」を挟む）→「動作確認」→「AIの下書き」に固定する。「AIの下書き」は常に本文の最後に置く
     - `<summary>` の後と `</details>` の前に空行を入れる。無いとGitHubが中の見出しや箇条書きをmarkdownとして解釈しない
     - 形:

       ```md
       ## AIの下書き

       <details>
       <summary>AIが書いた下書きを開く</summary>

       ### 概要

       ...

       ### 変更内容

       - ...

       ### 参考資料

       - [資料の題名](https://...)

       </details>
       ```
8. PR本文を `/tmp/claude/pr-body/<リポジトリ名>-<ブランチ名のスラッシュを - に置換>.md` に書き出す
   - 「レビューの深さの目安」節は `${CLAUDE_SKILL_DIR}/review-depth.md` をReadで読み、その文面をそのまま使う。選択肢のうち1つだけに `[x]` を付ける
     - 文面を変えたいときはこのファイルだけを編集する
     - 読めなかった場合は節を足さずにPR作成へ進み、足せなかった旨を報告する
   - どれに付けるかは差分の中身で決める。ユーザーに確認を求めて止まらない
     - 選択肢の文面が下の3つと違う場合は、意味の近いものに読み替えて選ぶ
     - 差分は見なくて OK: 挙動が変わらない変更だけのとき。文書・コメント・誤字の修正、整形のみ、挙動の変わらない改名など
     - 重点的にレビューしてほしい: 次のどれかに当たるとき。認証・認可・秘匿情報の扱い、データの削除や移行、外部へ送る・公開する処理、破壊的なコマンド、多くの利用箇所に効く共通部分、自動テストで確かめられていない挙動の変更
     - いつも通り: 上のどちらにも当たらないとき。迷ったらこれにする。「見なくて OK」へは、挙動が変わらないと言い切れるときだけ倒す
   - 先に `mkdir -p /tmp/claude/pr-body` する。ディレクトリが無いと書き込みに失敗する
   - 対象リポジトリ内には置かない。差分に混ざる
   - `$TMPDIR` は使わない。書き手と読み手で指す先が変わるうえ、名前が固定だと並行して動いた別のセッションと取り合う
   - 撮影した場合は、上限に収まるファイルだけを選ぶ:
     `find <成果物ディレクトリ> -maxdepth 1 -type f -size -10000k \( -name '*.png' -o -name '*.gif' -o -name '*.webm' \) | sort`
   - 録画はGIFを優先する。同じ名前のGIFとwebmが両方あればwebmを選ばない。GIFは画像として本文に埋め込まれて開いた時点で再生されるが、webmは再生ボタンを押すまで中身が見えない
   - ファイル名から先頭の `NN-` と拡張子を除き、ハイフンを空白に置き換えたものを代替テキストにする
   - 動作確認セクションを設け、各ファイルを `![代替テキスト](<絶対パス>)` の形で並べる
   - `gh` はこの参照をアップロード先のURLへ置換する。本文に書いた位置にそのまま入る
   - **インラインに置くのは、変更が分かる2枚まで。残りは `<details>` に畳む。**
     全部を並べると本文が数千〜数万pxのスクロールになり、肝心の説明が読まれなくなる
   - `<details>` の中のmarkdownをGitHubに解釈させるには、`<summary>` の後に空行が要る:

     ```md
     ## 動作確認

     ![key screen](<絶対パス>)

     <details>
     <summary>ほかの画面（N枚）</summary>

     ![other screen](<絶対パス>)

     </details>
     ```

   - `gh` の置換は本文へのテキスト置換なので、`<details>` の中に書いた参照もそのまま書き換わる
   - 前後比較は2列のテーブルに入れて横に並べる。縦の長さが半分になる
9. `gh repo view --json isInOrganization --jq .isInOrganization` でオーナー種別を確認してからドラフトPRを作成する
   - `true`（Organization所有）: `gh pr create --draft --reviewer @copilot --title <タイトル> --body-file <本文ファイル>`
   - `false`（個人アカウント所有）または取得に失敗: `--reviewer @copilot` を外して作成し、Copilotへは依頼していない旨を報告する
   - Copilotレビューの消費は依頼したユーザーのシートに紐づく。会社のCopilot Business/Enterpriseのシートを持っている場合、個人リポジトリでの依頼が会社のAIクレジットを使い、会社の利用明細にリポジトリ名とユーザー名が残る。判定できないときも依頼しない側へ倒す
   - 撮影した場合は、選んだファイルごとに `--attach '<絶対パス>'` を並べて渡す。本文に参照を書いてあればその位置がアップロード先のURLに書き換わり、本文に書いた代替テキストがそのまま使われるため `#代替テキスト` は不要
   - GIFは画像として扱われ、PNGと同じく代替テキストを持つ。動画はプレイヤーとして表示され、代替テキストを持たない（`gh`は動画への代替テキストの指定を拒否する。https://github.com/cli/cli/pull/14181 ）
   - 添付は1コマンドあたり50ファイルまで。超えるなら主要な導線に絞る
   - **ただし枚数は50ではなく本文の読みやすさで決める。目安は6枚。** 上限に収まっていても、読めない本文はレビューされない
   - 添付は必ずGitHub公式CLIの `--attach` で行う。GitHubのREST APIには添付をアップロードするエンドポイントが公開されていない。非公開の `uploads.github.com/user-attachments/assets` を直接叩いたり、画像をリポジトリへコミットしてそのURLを貼ったりしない
   - `--attach` は `gh` 2.99.0で `gh pr create`・`gh pr edit`・`gh pr comment` に入った（https://github.com/cli/cli/releases/tag/v2.99.0 ）。`gh --version` で確認し、2.99.0未満なら `--attach` と本文の画像参照を外して作成し、添付できなかった旨を必ず報告する
   - 一部の添付だけが失敗した場合、成功した分を伴ってPRは作成される。`gh` は最初に失敗したファイルでアップロードを止め、それ以降は送らない。上げられなかったファイルの参照はローカルパスのまま本文に残る（https://github.com/cli/cli/pull/14181 ）。終了コードは非0になるが標準出力にPRのURLが出るので、**URLが出ていればPRを作り直さない**
     - 残りは作成済みのPRへ `gh pr edit <PR番号> --body-file <本文ファイル> --attach '<絶対パス>' ...` で足す。本文ファイルは `gh pr view <PR番号> --json body --jq '.body'` で読み戻した、アップロード済みのURLとローカルパスが混ざった本文を使う。`gh` は本文中の参照のうち渡したファイルを指すものをアップロード先のURLへ書き換える
     - 足し直しは1回までにする。それでも失敗したら、添付できなかったファイルの参照を本文から外して `gh pr edit <PR番号> --body-file <本文ファイル>` で反映し、添付の一部が失敗した旨を報告する。ローカルパスの参照を残すと、レビュアーには壊れた画像として見える
   - 依頼する場合、`@copilot` の指定には `gh` 2.88.0以降が必要。それ未満やCopilot code reviewが使えないリポジトリではコマンドが失敗する
   - 失敗したら `gh pr view --json url,number` でPRが作成済みかを先に確認する
     - 未作成なら失敗の原因になったオプションを外して作り直す
     - 作成済みならPRはそのままにする（重複してPRを作らない）。添付が失敗していたら上の足し直しを行い、依頼や添付が失敗した旨を報告する
   - どちらの場合もCopilotへのレビュー依頼や添付が失敗したことを必ず報告する
   - レビューのeffort levelはコマンドから指定できない。Balancedにするにはリポジトリの Settings > Copilot > Code review での設定が必要
10. 撮影した場合は、作成したPRの本文で画像の表示幅を指定する
   - `--attach` が置換するのは markdown 参照 `![alt](path)` だけで、`<img>` は見ない。
     markdown には幅を指定する構文が無いため、**幅を効かせるにはPRを作ったあとに書き換えるしかない**
   - 手順:
     1. `gh pr view <PR番号> --json body --jq '.body' > <本文ファイル>` で置換済みの本文を読み戻す
     2. `![代替テキスト](https://github.com/user-attachments/...)` を
        `<img src="https://github.com/user-attachments/..." width="..." alt="代替テキスト">` に書き換える
        - モバイル幅の撮影（画像の幅が700px超）は `width="300"` が目安
        - デスクトップ幅の撮影は `width="600"` が目安
     3. `gh pr edit <PR番号> --body-file <本文ファイル>` で反映する
   - GIFも画像なのでこの書き換えの対象にする。幅はデスクトップ幅の撮影と同じ `width="600"` が目安
   - 動画はプレイヤーとして表示されるので、この書き換えの対象外
11. `gh pr comment <PR番号> --body "@codex review"` でCodexのレビューを起動
   - リポジトリでCodexのGitHub連携が有効でない場合は無反応になる。その場合は連携が未設定である旨を報告する
   - CodexとCopilotから返ってきたレビューは `/pr-fix` で取得・修正する

## エラーハンドリング
- 認証エラー時は手動PR作成URLを提供
- `gh auth refresh -s repo,read:org` で再認証案内

## 絶対に守るべきルール
- 関係のない変更はコミットに含めない
- 関係のない変更を消さない
- `git checkout`、`git restore`、`git reset`、`git stash` は使わない（ブランチ作成時の明示的stashは除く）
