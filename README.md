# Today I Said

[English](#english) · [日本語](#日本語) · [中文](#中文)

## English

Today I Said is a free Mac app that listens at home all day, transcribes what you and your family say, offline, and saves one text file a day with times and names. Any AI agent can read it.

**Free to use.** There are no ads, in-app purchases or subscriptions, and you do not need an account. It was sent to Apple for review on January 2, 2027, and cannot be downloaded yet. Once approved, it will come to the Mac App Store first in Japan, Singapore, Malaysia, the UK, Canada and Australia.

### A day looks like this

Made-up content in the app's real format.

```text
Tuesday, December 29, 2026

07:42  Me: It's a bit cold this morning. Let me turn the heating on first.
07:44  Mom: Wear another layer. It's colder outside.

12:20  Emma: What's for lunch?
12:20  Me: Let's make some noodles, with an egg.
12:48  Me: I'm going for a walk later. I'll return that book to the library, the one about bread.

18:35  Mom: Can you drive me to the hospital on Saturday?
18:35  Me: Sure. Let's leave at nine.
18:41  Emma: We're out of milk. Can you get some?

20:52  Me: I actually got a lot done today. That feels good.
```

![Lines of a day appear one by one with time and name. Then an AI agent answers “What do I need to do?” with three items, and the lines they came from are marked.](en/demo.gif)

The app's real window, shortened, with a made-up day. No sound. The green marks were added for the video. The agent's answer is an example: the app includes no AI agent. If yours runs in the cloud, the text is sent there.

### Use it with an AI agent

- Point Claude Code, Codex or any agent that reads files at the folder. Nothing to install and no API key.
- Put [this AGENTS.md](https://by19941204.github.io/today-i-said/en/sample/AGENTS.md) in the folder, so the agent knows how to read it.
- Try it now with three made-up days: [1](https://by19941204.github.io/today-i-said/en/sample/2026-12-27.txt), [2](https://by19941204.github.io/today-i-said/en/sample/2026-12-28.txt), [3](https://by19941204.github.io/today-i-said/en/sample/2026-12-29.txt). Ask: “What did I say I would do, and what did others ask me to do?”

### What it does

- As it was said. No summary, no rewriting, no scores. Each line is a time and what was said. Once a second person has read the passage, each line also starts with a name. Speech recognition does make mistakes, and things that sound like passwords are hidden.
- One plain text file a day, in the folder you choose.
- Any model can use it. There is no AI assistant in the app. Which one you use, and what you ask, is up to you. If you switch later, the record stays the same.
- Read a short, funny passage aloud, just once. The app learns your voice in under a minute.
- Have each family member who agrees read it too, under their own name.
- Talk as usual. It records only when someone speaks, and writes down who said what.
- Each day becomes one text file. Copy the whole day with one button and paste it into an AI, or save it in a synced folder that your AI can read.

### Limits

- It needs a Mac with Apple silicon and macOS 26 or later, and a microphone. 16 GB of memory is recommended.
- It only hears what reaches its microphone. It does not record the screen. If you talk on a call nearby, your own words are written down. The other side can be picked up only if it plays on a speaker.
- The sound is deleted once it is text, so you cannot listen again.
- Casual talk across a room still has many wrong words: [what we measured](https://by19941204.github.io/today-i-said/en/accuracy.html).

### Links

- [Free Mac app that transcribes what is said at home, for your AI agents | Today I Said](https://by19941204.github.io/today-i-said/en/)
- [Let Claude Code, Codex or any AI agent read what you said at home](https://by19941204.github.io/today-i-said/en/agents.html)
- [Transcribe only my voice and ignore the TV: tested on a Mac](https://by19941204.github.io/today-i-said/en/only-my-voice.html)
- [Claude Code diary: a journal written from what you said that day](https://by19941204.github.io/today-i-said/en/claude-code.html)
- [Keep a diary without writing: let AI turn your day into one](https://by19941204.github.io/today-i-said/en/diary.html)
- [AI prompts for a record of your day: diary, to-dos, weekly review](https://by19941204.github.io/today-i-said/en/prompts.html)
- [AGENTS.md or CLAUDE.md for personal notes: a tested template](https://by19941204.github.io/today-i-said/en/agents-md.html)
- [Mac mini always on? Use it as a voice log for your AI agent](https://by19941204.github.io/today-i-said/en/mac-mini.html)
- [Does the Mac mini have a microphone? No. What to use instead](https://by19941204.github.io/today-i-said/en/microphone.html)
- [All-day voice recorders compared: Plaud, Bee, Omi, Mac apps](https://by19941204.github.io/today-i-said/en/compare.html)
- [Limitless Pendant and Rewind alternatives for talk at home](https://by19941204.github.io/today-i-said/en/limitless.html)
- [Is an always-on recording app safe? Three checks you can run](https://by19941204.github.io/today-i-said/en/check.html)
- [Qwen3-ASR 1.7B vs Cohere Transcribe 2.0, tested on a Mac mini](https://by19941204.github.io/today-i-said/en/accuracy.html)

This repository holds the website only. The app's source code is not here. Questions: open an issue. Issues are public, so leave out private details.

## 日本語

Today I Saidは、家での会話を一日中聞き取り、Macの中だけ（オフライン）で文字起こしして、時刻と名前付きで1日1つのテキストファイルに残す無料のMacアプリです。サブスクなし。どのAIエージェントでも読めます。

**無料で使えます。** 広告、アプリ内課金、定期購入はなく、アカウントも要りません。2027年1月2日にAppleの審査に提出しました。まだダウンロードできません。審査を通過したら、Mac App Storeで、まず日本、シンガポール、マレーシア、イギリス、カナダ、オーストラリアから公開します。

### 一日の記録はこうなります

内容は作り話です。形式はアプリと同じです。

```text
2026年12月29日 火曜日

07:42  自分：今朝はちょっと寒いな。先に暖房をつけよう。
07:44  お母さん：もう一枚着なさい。外はもっと寒いよ。

12:20  美咲：お昼は何にする？
12:20  自分：麺にしよう。卵も入れて。
12:48  自分：あとで散歩に行くから、図書館にあのパンの本も返してくる。

18:35  お母さん：土曜日、病院まで車で送ってくれる？
18:35  自分：いいよ。9時に出よう。
18:41  美咲：牛乳がないよ。買ってきてくれる？

20:52  自分：今日はけっこう片づいた。気持ちいいな。
```

![一日の発言が、時刻と名前つきで1行ずつ現れます。次にAIエージェントが「私がやることは？」に3つ答え、元になった行に色が付きます。](ja/demo.gif)

画面は実際のアプリ（余白を詰めています）、中身は作り話です。音は出ません。緑の印は動画用に付けました。エージェントの答えは使い方の例で、AIエージェントはアプリに入っていません。クラウドのエージェントを使うと、文字はそこに送られます。

### AIエージェントで使う

- Claude CodeやCodexなど、ファイルを読めるエージェントに、フォルダを指定するだけです。追加のインストールも、APIキーもいりません。
- フォルダに[このAGENTS.md](https://by19941204.github.io/today-i-said/ja/sample/AGENTS.md)を置くと、エージェントが読み方を理解します。
- 作り話の3日分で今すぐ試せます：[1](https://by19941204.github.io/today-i-said/ja/sample/2026-12-27.txt)、[2](https://by19941204.github.io/today-i-said/ja/sample/2026-12-28.txt)、[3](https://by19941204.github.io/today-i-said/ja/sample/2026-12-29.txt)。「私がやると言ったことと、人に頼まれたことを並べて」と聞いてみてください。

### できること

- 話したとおりに。要約も、書き直しも、話し方の評価もしません。1行ごとに、時刻と話した内容を残します。2人目が文章を読んで声を登録すると、話した人の名前も付きます。ただし、聞き間違いはあります。パスワードらしいものは隠します。
- 1日1つの、普通のテキストファイル。選んだフォルダに保存します。
- どのAIでも使えます。アプリの中にAIアシスタントはありません。どのAIに何を聞くかは、あなた次第です。あとで乗り換えても、記録はそのまま使えます。
- 最初に一度だけ、笑い話をひとつ声に出して読みます。1分もかからずに、あなたの声を覚えます。
- 同意してくれた家族にも、それぞれの名前で読んでもらいます。
- あとは、いつもどおり話すだけです。話し声がしたときだけ録音し、誰が何を話したかを残します。
- 1日分が1つのテキストファイルになります。ボタンひとつで1日分をコピーしてAIに貼るか、AIが読める同期フォルダに保存してください。

### できないこと

- Appleシリコンと macOS 26以降のMac、それにマイクが必要です。メモリは16GBをおすすめします。
- 聞こえるのは、マイクに届く声だけです。画面や、Macの中で流れる音は記録しません。近くで通話すると、あなたの話したことは記録されます。スピーカーで通話すると相手の声もマイクに届くため、残ることがあります。
- 音声は文字にしたら削除するので、聞き直せません。
- マイクから離れて話す雑談では、まだ間違いが多く出ます：[測った結果](https://by19941204.github.io/today-i-said/ja/accuracy.html)。

### リンク

- [家で話したことを一日中自動で文字起こし、AIエージェントが読める無料Macアプリ｜Today I Said](https://by19941204.github.io/today-i-said/ja/)
- [Claude CodeやCodexなどのAIエージェントに、家での会話の記録を読ませる方法](https://by19941204.github.io/today-i-said/ja/agents.html)
- [テレビの声を除いて、自分の声だけを文字起こしする方法：Macで試した結果](https://by19941204.github.io/today-i-said/ja/only-my-voice.html)
- [Claude Codeで日記を自動で書く：その日に話したことから](https://by19941204.github.io/today-i-said/ja/claude-code.html)
- [書かない日記：一日に話したことを、AIで日記にする方法](https://by19941204.github.io/today-i-said/ja/diary.html)
- [一日の記録に使うAIプロンプト：日記、やることリスト、前に話したことの確認、週の振り返り](https://by19941204.github.io/today-i-said/ja/prompts.html)
- [個人の記録に使うAGENTS.md（CLAUDE.md）のひな形：あるときとないときを比べた](https://by19941204.github.io/today-i-said/ja/agents-md.html)
- [常時起動のMac miniの使い道：家の会話を記録して、AIエージェントに渡す](https://by19941204.github.io/today-i-said/ja/mac-mini.html)
- [Mac miniにマイクはある？ ありません。代わりに使えるもの](https://by19941204.github.io/today-i-said/ja/microphone.html)
- [一日中録音して文字起こしする方法を比較：Plaud、Bee、Omi、Macアプリ](https://by19941204.github.io/today-i-said/ja/compare.html)
- [Limitless PendantとRewindの代わりになるもの：家での会話を残すなら](https://by19941204.github.io/today-i-said/ja/limitless.html)
- [ずっと聞いているMacアプリは安全？ 自分でできる3つの確認](https://by19941204.github.io/today-i-said/ja/check.html)
- [Qwen3-ASR 1.7BとCohere Transcribe 2.0を比較：Mac miniで測った日本語の誤り率](https://by19941204.github.io/today-i-said/ja/accuracy.html)

このリポジトリはウェブサイトだけです。アプリのソースコードは入っていません。質問はIssueへどうぞ。公開されるので、個人的な内容は書かないでください。

## 中文

Today I Said 是免费的 Mac 应用：全天听你和家里人在家说的话，在 Mac 上离线转文字，每天存成一个带时间和名字的文字文件。不用订阅，哪个 AI agent 都能读。

**免费使用。** 没有广告，没有内购，没有订阅，也不用注册账号。2027年1月2日已提交苹果审核，现在还不能下载。审核通过后，先在日本、新加坡、马来西亚、英国、加拿大、澳大利亚区的 Mac App Store 上架。中国大陆区暂时没有。

### 一天的记录长这样

内容是编的，格式和应用里的一样。

```text
2026年12月29日，周二

07:42  我：今天早上有点冷，先把暖气打开。
07:44  妈妈：多穿一件，外面更冷。

12:20  小美：中午吃什么？
12:20  我：煮点面吧，加个鸡蛋。
12:48  我：等会儿去散步，顺便把那本讲做面包的书还给图书馆。

18:35  妈妈：星期六能开车送我去医院吗？
18:35  我：行，九点出发。
18:41  小美：牛奶没了，你能买点吗？

20:52  我：今天其实做了不少事，挺舒服的。
```

![一天里说的话带着时间和名字一句句出现。然后 AI agent 回答“我有什么事要做？”，列出三件事，并标出依据的是哪几句。](zh/demo.gif)

画面是应用的真实窗口（截短了空白），内容是编的，没有声音。绿色标记是为视频加的。agent 的回答是用法示例，应用里不带 agent。如果你的 agent 在云端，文字会发到那里。

### 交给 AI agent 用

- 让 Claude Code、Codex 或任何能读文件的 agent 读这个文件夹就行，不用装别的，也不用 API 密钥。
- 把[这份 AGENTS.md](https://by19941204.github.io/today-i-said/zh/sample/AGENTS.md) 放进文件夹，agent 就知道怎么读。
- 现在就能拿编好的三天试：[1](https://by19941204.github.io/today-i-said/zh/sample/2026-12-27.txt)、[2](https://by19941204.github.io/today-i-said/zh/sample/2026-12-28.txt)、[3](https://by19941204.github.io/today-i-said/zh/sample/2026-12-29.txt)。可以问：“列出我说过要做的事，还有别人让我办的事。”

### 它做什么

- 照原样记。不总结，不改写，不打分，每行就是时间和说的话。家里再有一个人录过声音以后，每行前面还会写上是谁说的。识别会有错字，听起来像密码的内容会隐去。
- 每天一个普通的文字文件，存在你选的文件夹里。
- 哪个模型都能用。应用里没有 AI 助手，用哪个、问什么，都由你定。以后换模型，记录照样能用。
- 第一次打开，照着屏幕把一小段话（一个小笑话）念一遍。不到一分钟，它就认识你的声音了。
- 家里人愿意的话，也各念一遍，写上自己的名字。
- 然后照常说话。有人说话才录，谁说了什么分开记。
- 每天变成一个文字文件。点一下就能复制一整天，贴给 AI；也可以存到 AI 能读的同步文件夹里。

### 限制

- 要 Apple 芯片、macOS 26 或更新的 Mac，还要一个麦克风。建议 16 GB 内存。
- 只听得到麦克风附近的话。不记录屏幕，也不从通话软件里录对方的声音；你在旁边打电话时，自己说的话会记下来，如果开着免提，对方的话偶尔也可能混进去。
- 声音转成文字后就删掉，没法重听。
- 离麦克风远、又是随口闲聊时，错字还是不少：[实测结果](https://by19941204.github.io/today-i-said/zh/accuracy.html)。

### 链接

- [免费离线的 Mac 语音转文字应用：全天记下在家说的话，给 AI agent 读 | Today I Said](https://by19941204.github.io/today-i-said/zh/)
- [让 Claude Code、Codex 等 AI agent 读到你每天在家说的话](https://by19941204.github.io/today-i-said/zh/agents.html)
- [只把自己的话转成文字，不记电视：在 Mac 上实测](https://by19941204.github.io/today-i-said/zh/only-my-voice.html)
- [用 Claude Code 自动写日记：根据当天说过的话](https://by19941204.github.io/today-i-said/zh/claude-code.html)
- [不用动手写的日记：把一天说的话，用 AI 写成日记](https://by19941204.github.io/today-i-said/zh/diary.html)
- [AI 提示词：用一天的记录写日记、理待办、查说过的话、做周回顾](https://by19941204.github.io/today-i-said/zh/prompts.html)
- [给个人笔记用的 AGENTS.md（CLAUDE.md）：一份实测过的模板](https://by19941204.github.io/today-i-said/zh/agents-md.html)
- [Mac mini 一直开着能做什么：把在家说的话记下来，交给 AI agent](https://by19941204.github.io/today-i-said/zh/mac-mini.html)
- [Mac mini 有麦克风吗？没有。可以用什么代替](https://by19941204.github.io/today-i-said/zh/microphone.html)
- [全天录音转文字怎么选：Plaud、Bee、Omi 和 Mac 应用对比](https://by19941204.github.io/today-i-said/zh/compare.html)
- [Limitless Pendant 和 Rewind 的替代：在家说的话用什么记](https://by19941204.github.io/today-i-said/zh/limitless.html)
- [一直开着麦克风的 Mac 应用安全吗？三个自己能做的检查](https://by19941204.github.io/today-i-said/zh/check.html)
- [Qwen3-ASR 1.7B 和 Cohere Transcribe 2.0 对比：Mac mini 实测中文、日语、英语错字率](https://by19941204.github.io/today-i-said/zh/accuracy.html)

这个仓库只放网页，没有应用的源代码。有问题请开 Issue。那里是公开的，别写私人内容。
