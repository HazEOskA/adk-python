# Agent Development Kit (ADK) 2.0

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/google/adk-python/blob/main/LICENSE)
[![PyPI version](https://img.shields.io/pypi/v/google-adk.svg)](https://pypi.org/project/google-adk/)
[![Python versions](https://img.shields.io/pypi/pyversions/google-adk.svg)](https://pypi.org/project/google-adk/)
[![PyPI downloads](https://static.pepy.tech/badge/google-adk/month)](https://pepy.tech/project/google-adk)
[![Continuous Integration](https://github.com/google/adk-python/actions/workflows/continuous-integration.yml/badge.svg)](https://github.com/google/adk-python/actions/workflows/continuous-integration.yml)
[![Docs](https://img.shields.io/badge/docs-latest-blue.svg)](https://adk.dev/)
[![r/agentdevelopmentkit](https://img.shields.io/badge/Reddit-r%2Fagentdevelopmentkit-FF4500?style=flat&logo=reddit&logoColor=white)](https://www.reddit.com/r/agentdevelopmentkit/)
<a href="https://codewiki.google/github.com/google/adk-python"><img src="https://www.gstatic.com/_/boq-sdlc-agents-ui/_/r/Mvosg4klCA4.svg" alt="Ask Code Wiki" height="20"></a>

<h2 align="center">
  <img src="https://raw.githubusercontent.com/google/adk-python/main/assets/agent-development-kit.png" width="256"/>
</h2>
<h3 align="center">
  高度な AI エージェントの構築・評価・デプロイを、柔軟かつ細かく制御しながら行える、オープンソースのコードファーストな Python フレームワークです。
</h3>
<h3 align="center">
  主要リンク：
  <a href="https://adk.dev/">ドキュメント</a>、
  <a href="https://github.com/google/adk-recipes">サンプル</a>、
  <a href="https://github.com/google/adk-web">ADK Web</a>。
</h3>
<h3 align="center">
  他の言語向けの ADK：
  <a href="https://github.com/google/adk-java">ADK Java</a>、
  <a href="https://github.com/google/adk-kotlin">ADK Kotlin</a>、
  <a href="https://github.com/google/adk-go">ADK Go</a>、
  <a href="https://github.com/google/adk-js">ADK TypeScript</a>。
</h3>

Agent Development Kit（ADK）は、ソフトウェア開発の原則を AI エージェントの開発に取り入れた、
柔軟でモジュール化されたフレームワークです。単純なタスクから複雑なシステムまで、
エージェントのワークフローの構築、デプロイ、オーケストレーションを簡素化するように設計されています。
Gemini 向けに最適化されている一方で、ADK は[特定のモデルに依存せず](https://adk.dev/agents/models/)、
デプロイ先にも依存せず、他のフレームワークとも連携できます。

## ✨ 主な機能

- **ワークフローランタイム**：
  エージェント型アプリケーションの決定論的な実行フローを組み立てるための
  [グラフベースの実行エンジン](https://adk.dev/graphs/)です。ルーティング、ファンアウト／ファンイン、
  ループ、リトライ、状態管理、動的ノード、人間の介在（Human-in-the-loop）、
  ネストされたワークフローに対応しています。

- **Task API**：
  [構造化されたエージェント間のタスク委譲](https://adk.dev/workflows/collaboration/)を実現します。
  マルチターンのタスクモード、シングルターンでの出力制御、複数の委譲パターンの組み合わせ、
  人間の介在、ワークフローノードとしてのタスクエージェントに対応しています。

- **モジュール型マルチエージェントシステム**：複数の専門エージェントを柔軟な階層構造に組み合わせ、
  スケーラブルなアプリケーションを設計できます。

- **豊富なツールエコシステム**：組み込み済みのツール、カスタム関数、OpenAPI 仕様、MCP ツールを活用したり、
  既存のツールを統合したりすることで、エージェントに多様な機能を持たせられます。
  Google のエコシステムとも緊密に連携できます。

- **コードファーストの開発**：エージェントのロジック、ツール、オーケストレーションを Python で直接定義することで、
  高い柔軟性とテスト容易性を確保し、バージョン管理もしやすくなります。

- **Agent Config**：コードを書かずにエージェントを構築できます。
  [Agent Config](https://adk.dev/agents/config/) 機能をご覧ください。

- **ツール実行の確認**：明示的な確認やカスタム入力によってツールの実行を制御できる
  [ツール確認フロー（HITL）](https://adk.dev/tools-custom/confirmation/)を利用できます。

- **ライブ・音声エージェント**：双方向ストリーミングを使用して、
  [リアルタイムの音声・オーディオ・動画エージェント](https://adk.dev/live/)を構築できます。

- **Agent2Agent（A2A）**：[A2A プロトコル](https://adk.dev/a2a/)を通じて、エージェントを他のエージェントに公開したり、
  リモートエージェントを呼び出したりできます。

- **組み込みの評価機能**：エージェントの最終応答と、そこに至るまでの各ステップの実行過程を、
  テストケースに照らして[評価](https://adk.dev/evaluate/)できます。

- **柔軟なデプロイ先**：エージェントを簡単にコンテナ化し、Cloud Run にデプロイできます。
  Gemini Enterprise Agent Platform の Agent Runtime（旧 Vertex AI Agent Engine）を使用すれば、
  シームレスにスケールできます。

## 🚀 インストール

### 安定版（推奨）

ADK の最新安定版は `pip` を使ってインストールできます：

```bash
pip install google-adk
```

**動作要件：** Python 3.11 以上。

推移的依存関係に起因する問題を防ぐため、Python 3.11 から 3.15 に対応した、
ADK が提供する制約ファイル（constraints ファイル）を使用してインストールすることを推奨します。

お使いの Python のバージョンに対応する制約ファイルを選択してください：

```bash
# For example, for Python 3.11
curl -fL -o constraints-3.11.txt https://raw.githubusercontent.com/google/adk-python/main/constraints-3.11.txt &&
  python3.11 -m pip install google-adk -c constraints-3.11.txt &&
  rm constraints-3.11.txt
```

オプションのインテグレーションをインストールするには、次のコマンドを実行します：

```bash
pip install "google-adk[extensions]"
```

リリースはおおむね 2 週間に 1 回行われます。

### 開発版

バグ修正や新機能は、まず GitHub の main ブランチにマージされます。
PyPI の正式リリースにまだ含まれていない変更を利用したい場合は、main ブランチから直接インストールできます：

```bash
pip install git+https://github.com/google/adk-python.git@main
```

注意：開発版は最新のコミットから直接ビルドされます。最新の修正や機能が含まれる一方で、
安定版にはない実験的な変更や不具合が含まれる可能性もあります。主に今後の変更の検証や、
正式リリース前に重要な修正を利用する目的で使用してください。

## クイックスタート

エージェントのプロジェクトを作成します：

```bash
adk create my_agent
```

このコマンドでは、使用するモデルと認証方法を選択します。たとえば、
[Google AI Studio](https://aistudio.google.com/apikey) で取得した Gemini API キーを利用できます。
`my_agent` フォルダーには `agent.py`、`__init__.py`、キーを格納する `.env` ファイル、
および `.env` を除外対象として指定した `.gitignore` が作成されます。

> **初めての方へ：** ADK のアプリケーションは、主に 2 つのクラスを使用して構築します。
> **`Agent`**（AI の指示、ツール、振る舞いを定義）と、
> **`Workflow`**（グラフベースのフローでエージェントとタスクをオーケストレーション）です。

`agent.py` では、ADK が実行するエントリーポイントである `root_agent` を定義します。
`Agent` または `Workflow` を指定できます。

### Agent

```python
from google.adk import Agent

root_agent = Agent(
    name="greeting_agent",
    model="gemini-3.5-flash",
    instruction="You are a helpful assistant. Greet the user warmly.",
)
```

### Workflow

```python
from google.adk import Agent, Workflow

generate_fruit_agent = Agent(
    name="generate_fruit_agent",
    instruction="Return the name of a random fruit. Return only the name.",
)

generate_benefit_agent = Agent(
    name="generate_benefit_agent",
    instruction="Tell me a health benefit about the specified fruit.",
)

root_agent = Workflow(
    name="root_agent",
    edges=[("START", generate_fruit_agent, generate_benefit_agent)],
)
```

### ローカルで実行する

```bash
# Interactive CLI
adk run path/to/my_agent

# Web UI (supports multi-agent directories or pointing directly to a single agent folder)
adk web path/to/agents_dir
```

### 開発用 UI

組み込みの開発用 UI を利用して、エージェントのテスト、評価、デバッグ、デモを行うことができます。

[![ADK Web UI](https://raw.githubusercontent.com/google/adk-python/main/assets/adk-web-dev-ui.png)](https://youtu.be/TEjqk0eeNy8)

[![Watch on YouTube](https://img.shields.io/badge/YouTube-Watch%20ADK%20Web%20Demo-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtu.be/TEjqk0eeNy8)

### エージェントを評価する

`adk eval` を使用するには、評価用の依存パッケージが必要です：

```bash
pip install "google-adk[eval]"
```

同梱のサンプルは実際のモデルを呼び出します。Gemini API を使用する場合は `GOOGLE_API_KEY` を設定するか、
Vertex AI を構成してください。詳しくは
[評価の実行方法](https://github.com/google/adk-python/blob/main/contributing/samples/evaluation/README.md#how-evaluation-runs)
をご覧ください。その後、このリポジトリをクローンしたディレクトリのルートからサンプルを実行します：

```bash
adk eval \
    contributing/samples/evaluation/home_automation_agent \
    contributing/samples/evaluation/basic_criteria/home_automation.evalset.json \
    --config_file_path contributing/samples/evaluation/basic_criteria/eval_config.json
```

### 🚀 デプロイの選択肢

Docker コンテナを使用してエージェントをローカルにデプロイする：

```bash
adk deploy docker --with_ui <agent-folder>
```

Google Cloud（Cloud Run）にエージェントをデプロイする：

```bash
adk deploy cloud_run --with_ui <agent-folder>
```

デプロイ先のサービスに環境変数を設定するには、変数ごとに `--env` を 1 回指定します：

```bash
adk deploy cloud_run --with_ui --env GOOGLE_GENAI_USE_ENTERPRISE=1 <agent-folder>
```

`adk deploy agent_engine` は [Agent Runtime](https://adk.dev/deploy/agent-runtime/) に、
`adk deploy gke` は [Google Kubernetes Engine](https://adk.dev/deploy/gke/) にデプロイします。
すべての選択肢については、[エージェントのデプロイ](https://adk.dev/deploy/)をご覧ください。

## 📚 ドキュメント

- **はじめに**： https://adk.dev/
- **ガイド**：エージェント、ツール、イベント、プラグイン、ワークフローについて、
  タスクに沿って手順を解説した [`docs/guides/`](https://github.com/google/adk-python/tree/main/docs/guides) をご覧ください。
- **サンプル**：実行可能なエージェントの例は、
  [`contributing/samples/`](https://github.com/google/adk-python/tree/main/contributing/samples) にあります。

## 🤝 コントリビューション

コミュニティからのコントリビューションを歓迎します。バグ報告、機能リクエスト、ドキュメントの改善、
コードの提供など、どのような貢献であっても、まず以下をご覧ください：

- [コントリビューションの一般的なガイドラインと流れ](https://adk.dev/community/contributing-guide/)。
- [コードのコントリビューションガイドライン](https://github.com/google/adk-python/blob/main/CONTRIBUTING.md)。

## コミュニティリポジトリ

[adk-python-community リポジトリ](https://github.com/google/adk-python-community)では、
コミュニティが提供するツール、サードパーティーサービスとの連携機能、デプロイスクリプトなど、
ADK のコア機能を拡張するエコシステムが成長しています。

## バイブコーディング（Vibe Coding）

バイブコーディングでエージェントを開発したい場合は、ADK のドキュメントサイトで公開されている
[llms.txt](https://adk.dev/llms.txt) と [llms-full.txt](https://adk.dev/llms-full.txt) を LLM のコンテキストとして使用できます。
前者は要約版、後者は大きなコンテキストウィンドウを持つ LLM 向けの完全版ドキュメントです。

## 📄 ライセンス

このプロジェクトは Apache License 2.0 の下でライセンスされています。詳細は
[LICENSE](https://github.com/google/adk-python/blob/main/LICENSE) ファイルをご覧ください。
本ファイルは英語版 README を翻訳した非公式の日本語版（AI 支援による翻訳草稿）です。正式な情報は英語版を参照してください。

______________________________________________________________________

*エージェント開発を楽しみましょう！*
