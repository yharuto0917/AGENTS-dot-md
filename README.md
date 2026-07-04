# AGENTS dot md

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-0.1.0-brightgreen.svg)](package.json)

このリポジトリはyharuto0917が普段用いているAgent向けドキュメントをまとめたものです。これにはAGENTS.mdとCLAUDE.mdが内包されており、Google Antigravity、Claude Code、Codexなどの主要エージェントに対応します。

## ディレクトリ構成

- `AGENTS.md`: Google AntigravityなどのAIエージェント向けの開発フロー、ブランチ戦略、コミットメッセージ等のルールが記載された統括的な構築戦略ファイルです。
- `CLAUDE.md`: Claude Code等のエージェントに読み込ませるためのドキュメントです。
- `package.json`: 本プロジェクトの情報やバージョン情報が定義されています。

## 使い方

このリポジトリ内のドキュメントを自身のプロジェクトに配置することで、AIエージェントに統一された開発ルールを適用できます。

1. 本リポジトリ内の `AGENTS.md` および `CLAUDE.md` を、対象となるプロジェクトのルートディレクトリにコピーまたは配置します。
2. AIエージェントがワークスペースのルートからこれらのファイルを読み込み、記載された指示（行動規範、コミットメッセージ、PR作成ルールなど）に従って開発を支援します。
3. プロジェクトの要件や技術方針に合わせて、各ファイルの内容を適宜カスタマイズしてご活用ください。
