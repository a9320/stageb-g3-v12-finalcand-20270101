# CHUNKS_MANIFEST · givegpt.rar · base64 分块（12 块）

**目标文件**：`givegpt.rar`，67633 字节，SHA-256 `6ef45931462d5a2fd1f6519d77715b717498de98a02f1b261e1f014e25162e7e`。
**拼法**：按 part01 → part12 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 90180 个字符的 base64 串；`base64.b64decode(...)` 后应为 67633 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `e6a308bc7f572ca22c4abdda800284344c4626966878b7f3104b717b7f7e4a2d` | 6000 | `dc5f78febc9a781dc341fbb2f158491fbea08d7c74832352719fd75c5f454ec1` |
| `part02.txt` | 8000 | `40de31142b15a117f1502b83d0833508cfa4d93bfcd2e4907fc7102e650e790c` | 6000 | `3c97e4b2c9b91beda7ec67e50294ccf749760555a110a24fdb2a40229a14b712` |
| `part03.txt` | 8000 | `049a1728c14026c123ed6e626de5bca608d7e60feb724f9b779d5f5fd1fd5423` | 6000 | `8aaa12e25a7fa49adb2de1f5e97ec3d4f95e790e96792034da429ce18474af56` |
| `part04.txt` | 8000 | `8710d779f9cd7d73814b099c8ccbd3113282eeb99f0a1b25b354d94d0ab02877` | 6000 | `2a663dda7ba06532217926cae83bc31d2a073c8d138b3ead344b7fd43dc522fc` |
| `part05.txt` | 8000 | `8b755ba3b117c77ad7e073c1e0a0bcca24566ca4bde18fb92d91bab3a7fad0e5` | 6000 | `65c25e45ff6fbf0d26e0dd52a574ef540109be99d29f126ee9b332c5e269aa85` |
| `part06.txt` | 8000 | `c3431a3f31397c242cbc3863dd891276a211a5efc4a1665646cb38d453007ee2` | 6000 | `ec73e960b6d1f012ed8bf3b512efb933334ed3baeb27e5f88c0827b6c5b76337` |
| `part07.txt` | 8000 | `8cd78fad00ddeca84851482b2190671f2adb1c2c4b92314c6f1ff0ee5f388d87` | 6000 | `7f989c66d7dfbbd16843c2dd4642b3a5b7202981ac7410dd8eb5621b79400aa8` |
| `part08.txt` | 8000 | `a2e169daf8daf1b9f61a548e3b82e304f4a9275a274927f446be03488e4a6e29` | 6000 | `614c19558e4b29767a59328f6c16382482c69b7c4ec9659fd9527f512b835914` |
| `part09.txt` | 8000 | `b325f939fc7557ecd1569bd881ec1c3e67ceb231184b66c9ec0779b8d6644a8e` | 6000 | `1e053b390072bc1bf319e4dbcd6a0126dabc7405eb874d4228aeac41853efd41` |
| `part10.txt` | 8000 | `1c8d71e2fdb9978eebbc859522b7fb771d972069a5a7a418295f8079f5f6fca6` | 6000 | `c694713658eda0e142a377725a30fb3bee16d69f2fbfacfcb272542f49e4a8aa` |
| `part11.txt` | 8000 | `51130fcb0d1ac1ed39c8ae517cba4554d92aabb2bb89f01b7eda3ee5a8d43cf3` | 6000 | `764b951f8ee5f4f035caa540c6585725a8818d57845f3a54a75730321eef085a` |
| `part12.txt` | 2180 | `0ec3fcc91e67a94926654754c63b261ee9f713554e2d9ef75cf62b9785b18b80` | 1633 | `983e3de0103b2057a487839ed2d19dd22c7472a7019f92c54e026f10033c3ba3` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "e6a308bc7f572ca22c4abdda800284344c4626966878b7f3104b717b7f7e4a2d", "decoded_bytes": 6000, "decoded_sha256": "dc5f78febc9a781dc341fbb2f158491fbea08d7c74832352719fd75c5f454ec1"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "40de31142b15a117f1502b83d0833508cfa4d93bfcd2e4907fc7102e650e790c", "decoded_bytes": 6000, "decoded_sha256": "3c97e4b2c9b91beda7ec67e50294ccf749760555a110a24fdb2a40229a14b712"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "049a1728c14026c123ed6e626de5bca608d7e60feb724f9b779d5f5fd1fd5423", "decoded_bytes": 6000, "decoded_sha256": "8aaa12e25a7fa49adb2de1f5e97ec3d4f95e790e96792034da429ce18474af56"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "8710d779f9cd7d73814b099c8ccbd3113282eeb99f0a1b25b354d94d0ab02877", "decoded_bytes": 6000, "decoded_sha256": "2a663dda7ba06532217926cae83bc31d2a073c8d138b3ead344b7fd43dc522fc"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "8b755ba3b117c77ad7e073c1e0a0bcca24566ca4bde18fb92d91bab3a7fad0e5", "decoded_bytes": 6000, "decoded_sha256": "65c25e45ff6fbf0d26e0dd52a574ef540109be99d29f126ee9b332c5e269aa85"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "c3431a3f31397c242cbc3863dd891276a211a5efc4a1665646cb38d453007ee2", "decoded_bytes": 6000, "decoded_sha256": "ec73e960b6d1f012ed8bf3b512efb933334ed3baeb27e5f88c0827b6c5b76337"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "8cd78fad00ddeca84851482b2190671f2adb1c2c4b92314c6f1ff0ee5f388d87", "decoded_bytes": 6000, "decoded_sha256": "7f989c66d7dfbbd16843c2dd4642b3a5b7202981ac7410dd8eb5621b79400aa8"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "a2e169daf8daf1b9f61a548e3b82e304f4a9275a274927f446be03488e4a6e29", "decoded_bytes": 6000, "decoded_sha256": "614c19558e4b29767a59328f6c16382482c69b7c4ec9659fd9527f512b835914"}, {"part": "part09.txt", "chars": 8000, "text_sha256": "b325f939fc7557ecd1569bd881ec1c3e67ceb231184b66c9ec0779b8d6644a8e", "decoded_bytes": 6000, "decoded_sha256": "1e053b390072bc1bf319e4dbcd6a0126dabc7405eb874d4228aeac41853efd41"}, {"part": "part10.txt", "chars": 8000, "text_sha256": "1c8d71e2fdb9978eebbc859522b7fb771d972069a5a7a418295f8079f5f6fca6", "decoded_bytes": 6000, "decoded_sha256": "c694713658eda0e142a377725a30fb3bee16d69f2fbfacfcb272542f49e4a8aa"}, {"part": "part11.txt", "chars": 8000, "text_sha256": "51130fcb0d1ac1ed39c8ae517cba4554d92aabb2bb89f01b7eda3ee5a8d43cf3", "decoded_bytes": 6000, "decoded_sha256": "764b951f8ee5f4f035caa540c6585725a8818d57845f3a54a75730321eef085a"}, {"part": "part12.txt", "chars": 2180, "text_sha256": "0ec3fcc91e67a94926654754c63b261ee9f713554e2d9ef75cf62b9785b18b80", "decoded_bytes": 1633, "decoded_sha256": "983e3de0103b2057a487839ed2d19dd22c7472a7019f92c54e026f10033c3ba3"}]
```

