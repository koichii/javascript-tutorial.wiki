# JSON (JavaScript Object Notation)

JavaScript のデータ定義文をベースとした、簡易的なデータ定義言語。
文字コードは UTF-8 固定。

```Json
{
  "Image": {
    "Width":  800,
    "Height": 600,
    "Title":  "View from 15th Floor",
    "Thumbnail": {
      "Url":    "http://www.example.com/image/481989943",
      "Height": 125,
      "Width":  100
    },
    "Animated" : false,
    "IDs": [116, 943, 234, 38793]
  }
}
```

- 文字列： "..."
- オブジェクト： {"name": value, ...}
- 配列（array）： [ value, ...]
- その他： null, true, false

RFC 8259 https://www.rfc-editor.org/info/rfc8259