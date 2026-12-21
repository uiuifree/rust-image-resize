# 変更履歴

この crate の利用者に関係する変更をこのファイルに記録します。

書き方は [Keep a Changelog](https://keepachangelog.com/ja/1.1.0/) に、版の付け方は [Semantic Versioning](https://semver.org/lang/ja/) に従います。

## [0.2.0] - 2026-12-21

### 変更

- **互換性の変更:** 依存の `image` を 0.25 に上げた。`ImageConvert::from_image` の引数と `ImageConvert::resize` の戻り値の `DynamicImage` は `image` 0.25 の型になるので、これらを使っている場合は利用側の `image` も 0.25 に上げる。`ImageFile`・`ImageFile::new`・`resize_and_webp` の使い方は変わらない
- 依存の `webp` を 0.3.1、`sha3` を 0.12 に上げた。ファイル名に入るハッシュは前の版と同じ
- 依存の更新により、ビルドに Rust 1.89 以上が要る
