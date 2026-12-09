# Dimensional Drawing — プロジェクト概要

[English](README.en.md) | **日本語** | [한국어](README.ko.md) | [简体中文](README.zh-CN.md)

このページは概要であり、全文の翻訳ではありません。詳しいコマンドと現在の動作は、リンク先の主要ドキュメントを参照してください。

Dimensional Drawing は、UI コンポーネントを寸法付きの図面にし、その図面をアニメーション化する 2 つのエージェントスキルです。このリポジトリは [enesozturk/dimensional-drawing](https://github.com/enesozturk/dimensional-drawing) のフォークです。

## 主な内容

- 余白、間隔、角丸、レイヤー、配置を変数と注釈付きのビューで示すモノクロ図面。
- ソースファイル、Storybook、URL、スクリーンショットを参照に使用。未知の寸法は `[TBD]` のまま保持。
- 完成した図面を動かすモーションスキルと、Claude Motion または Playwright・ffmpeg を使う描画経路。

## はじめに

[メイン README](../../README.md) と HTML の作例を確認し、図面またはモーションの手順を選びます。[ヘッドレスアダプターのガイド](../../skills/dimensional-drawing-motion/adapters/headless/README.md) に Node.js 18 以降、ffmpeg、依存関係と描画コマンドの説明があります。

## 対応範囲と制限

- 図面はコンポーネントの構造に集中し、本文の文言は意図的に省きます。不明な寸法を捏造しません。
- 上流 README は Claude Motion とヘッドレス描画を説明し、その他のアニメーションライブラリは未検証としています。元の MIT ライセンスと著作者表記を維持します。

## よくある質問

### スクリーンショットから作れますか？

参照として利用できます。ただし、画像から確認できない寸法を測定済みとして扱わず、不明のまま残します。

### 動画の書き出しには Claude が必要ですか？

Playwright、Chromium、ffmpeg を使うヘッドレスアダプターもあります。別の描画経路なので、専用の設定手順を確認してください。

## 関連ドキュメント

- [README](../../README.md)
- [Drawing skill](../../skills/dimensional-drawing/SKILL.md)
- [Motion skill](../../skills/dimensional-drawing-motion/SKILL.md)
- [Headless renderer](../../skills/dimensional-drawing-motion/adapters/headless/README.md)
- [Examples](../../skills/dimensional-drawing/examples)
- [License](../../LICENSE)
