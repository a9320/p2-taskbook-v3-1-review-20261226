# CHUNKS_MANIFEST · givegpt.rar · base64 分块（6 块）

**目标文件**：`givegpt.rar`，33414 字节，SHA-256 `72ac9da1beecea396771b17b2e3711bb55ac9d26376405b0d411e78b2bbd6e7f`。
**拼法**：按 part01 → part06 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 44552 个字符的 base64 串；`base64.b64decode(...)` 后应为 33414 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `9ebac505b48ca66122e1fd140ee7105082071bea9d0f574566315069c5cf8849` | 6000 | `8427c29b359810171d4f4810fab6571894d99895c3ce013a79d5e6ae0391a343` |
| `part02.txt` | 8000 | `dc6b7bbdcd7a1b3ae4ee61de7c91c0fa91bcdc6abdfc9a0473703ac2227e36a5` | 6000 | `25365b508081a0ee1fa2c4ffbdd3bd716e641c2d83b8c10105571cd31b86c799` |
| `part03.txt` | 8000 | `c3a74552d100d23b6b8548e2fd8bb8866b5974fd814ed6711ab08ddcdb8dca7d` | 6000 | `c488b38d3b143679d31777ec07dd1a5a29893f9d7731750d9df10a30533a476d` |
| `part04.txt` | 8000 | `ad1063033a838af828fc6d52d4fe7e44004422d59136f14f1b69335c31b57d6c` | 6000 | `434920bc86536f626c260c3ec77bd7d97d3f0d75c45dbac36c72dcf19e58a037` |
| `part05.txt` | 8000 | `2d5a5cc8f12d5e421c640f868b43bfc6f2d550f4d0eda6d279724adb84063723` | 6000 | `f3efb9607c065f097ff9902fbb2270689783e9de8db1be2d338ac44bbb9f451b` |
| `part06.txt` | 4552 | `c03c576a905d05f679d1afca14ecd28952f5f58e606816031a91e3da5871dcd1` | 3414 | `1d07a5ea73fc674c0f96ad9cf9e493bb71da58f805de96dd463d4e309b07f420` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "9ebac505b48ca66122e1fd140ee7105082071bea9d0f574566315069c5cf8849", "decoded_bytes": 6000, "decoded_sha256": "8427c29b359810171d4f4810fab6571894d99895c3ce013a79d5e6ae0391a343"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "dc6b7bbdcd7a1b3ae4ee61de7c91c0fa91bcdc6abdfc9a0473703ac2227e36a5", "decoded_bytes": 6000, "decoded_sha256": "25365b508081a0ee1fa2c4ffbdd3bd716e641c2d83b8c10105571cd31b86c799"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "c3a74552d100d23b6b8548e2fd8bb8866b5974fd814ed6711ab08ddcdb8dca7d", "decoded_bytes": 6000, "decoded_sha256": "c488b38d3b143679d31777ec07dd1a5a29893f9d7731750d9df10a30533a476d"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "ad1063033a838af828fc6d52d4fe7e44004422d59136f14f1b69335c31b57d6c", "decoded_bytes": 6000, "decoded_sha256": "434920bc86536f626c260c3ec77bd7d97d3f0d75c45dbac36c72dcf19e58a037"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "2d5a5cc8f12d5e421c640f868b43bfc6f2d550f4d0eda6d279724adb84063723", "decoded_bytes": 6000, "decoded_sha256": "f3efb9607c065f097ff9902fbb2270689783e9de8db1be2d338ac44bbb9f451b"}, {"part": "part06.txt", "chars": 4552, "text_sha256": "c03c576a905d05f679d1afca14ecd28952f5f58e606816031a91e3da5871dcd1", "decoded_bytes": 3414, "decoded_sha256": "1d07a5ea73fc674c0f96ad9cf9e493bb71da58f805de96dd463d4e309b07f420"}]
```

