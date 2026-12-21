# uiuifree-image-convert

[![crates.io](https://img.shields.io/crates/v/uiuifree-image-convert.svg)](https://crates.io/crates/uiuifree-image-convert)
[![docs.rs](https://docs.rs/uiuifree-image-convert/badge.svg)](https://docs.rs/uiuifree-image-convert)

Web サイトに載せる画像を、決まった大きさに縮めて WebP も一緒に作るためのライブラリです。

- 長い辺が指定の大きさを超える画像を、縦横の比を保ったまま縮める（小さい画像は大きくしない）
- 縮めた画像と同じ大きさの WebP を書き出す
- 書き出したファイルの名前・大きさ・ファイルサイズを `ImageFile` で返す

## 導入

```toml
[dependencies]
uiuifree-image-convert = "0.2"
```

Rust 1.89 以上が要ります。ファイルサイズを読むのに Unix の API を使うため、Linux と macOS で動きます。

## 使い方

### 縮めて WebP も作る

```rust
use std::path::Path;
use uiuifree_image_convert::resize_and_webp;

let (image, webp) = resize_and_webp(Path::new("./storage/photo.jpg"), 1200, "large").unwrap();
println!("{} {}x{}", image.url, image.width, image.height);
println!("{}", webp.url);
```

元の画像と同じフォルダに、次の 2 つのファイルを書き出します。

- `<name>_<元のファイル名>_<フォルダのパスのハッシュ>.<元の拡張子>`: 縮めた画像
- `<name>_<元のファイル名>_<フォルダのパスのハッシュ>.webp`: 同じ大きさの WebP

ハッシュはフォルダのパスの SHA3-256 です。同じフォルダの同じ画像からは、いつも同じ名前のファイルができます。

### 1 つずつ変換する

```rust
use std::path::Path;
use uiuifree_image_convert::{ImageConvert, ImageFile};

// 長い辺を 500 px 以下に縮めて保存する
ImageConvert::new(Path::new("./photo.jpg")).unwrap()
    .resize(500, Path::new("./photo_small.jpg")).unwrap();

// WebP（品質 75）で書き出す
ImageConvert::new(Path::new("./photo.jpg")).unwrap()
    .write_webp(Path::new("./photo.webp")).unwrap();

// PNG（RGB 8 bit。透明な部分は残らない）で書き出す
ImageConvert::new(Path::new("./photo.jpg")).unwrap()
    .write_png(Path::new("./photo.png")).unwrap();

// 画像のファイルの情報を読む
let file = ImageFile::new(Path::new("./photo.jpg")).unwrap();
println!("{} {}x{} {} bytes", file.name, file.width, file.height, file.size);
```

`ImageConvert::from_image` に [`image`](https://crates.io/crates/image) 0.25 の `DynamicImage` を渡すと、読み込み済みの画像も変換できます。

## ライセンス

MIT
