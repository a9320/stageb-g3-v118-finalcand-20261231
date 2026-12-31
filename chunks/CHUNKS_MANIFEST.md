# CHUNKS_MANIFEST · givegpt.rar · base64 分块（11 块）

**目标文件**：`givegpt.rar`，64197 字节，SHA-256 `904f34a3453432ca785fb2c9a583a0bfcecad9490d2cb4fc6fedf95e917eb64d`。
**拼法**：按 part01 → part11 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 85596 个字符的 base64 串；`base64.b64decode(...)` 后应为 64197 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `155e6aa28e69ebee518818c902e849d1d21cd2662f50e684c802610a57c7bbca` | 6000 | `cfc703a05b82d72276c0a98dbc54e8eda668a7dd23c477bb0531d851d55932c1` |
| `part02.txt` | 8000 | `903685157efabf48db843d67c216955ff497f03872a34ebe8d007074c2285c93` | 6000 | `b096acb87d22afba87b389e1e2624414d0929f87feb893a63ea0593a0fb3e12b` |
| `part03.txt` | 8000 | `96610ba5691430f93364aae199b2e116a55c10d77b2fe0cc0806d1dcbb15c4b3` | 6000 | `50823003672dd73c3d0af007ca7f3ee2da5c4055724875d69f94d86099c75b60` |
| `part04.txt` | 8000 | `db342f52cb875e72341971036f8f578875ee7d73607ce5a5a34431f0de05732b` | 6000 | `c37a0344de2b31ef5109d9d97887fca83ab152353f4611b24eecd66d24511048` |
| `part05.txt` | 8000 | `e576cc8b2843f57303f41b4aaa0a9b6e9332852a79ebf32111ea8a4765001888` | 6000 | `8cbd2a1720c8e427414ebdd39631ae7cebb99ea93d187b8148b821af8c7d0687` |
| `part06.txt` | 8000 | `648545f1a7686e2cdd4c5727f61fc7c90e79af87331745aab608b76aa514b99d` | 6000 | `a7e4d55793eb3859d32b7644d7e042b4265350fb4dc368a49b43f9617b01dccc` |
| `part07.txt` | 8000 | `090cd9f76baa41a6450b65e21e2cece996cd9fd6e27d2654e98f0d5fa038eea5` | 6000 | `e429e8dc403d1ae4c499e65da16b26e1fb39a7c3ab7962e95b6280c33baa8dfa` |
| `part08.txt` | 8000 | `98c8e23d01ea400ac1b0bab1658c4cd16afb9e84cd9da9162344278040d226a1` | 6000 | `2de0217dee11a79e669b8341137d3280c99a41f5b912e2a5562bb05832280245` |
| `part09.txt` | 8000 | `1e451fa672441f2c6c056a16f5928f7c97a71a475b9ed0f1b9c7ea087fbf7e06` | 6000 | `bb819592b6a543954c02ac4054041292b3cc1afa5472d3cba1ad169bddfbf2fb` |
| `part10.txt` | 8000 | `88690c89652aa839a4dc8970911eeb29536f86ed415ef1c48361e7d7d8ed6dae` | 6000 | `5c663994cb6d6c836bce72498a0b94aa4d4e131d236c2763720fd5e14bd96a58` |
| `part11.txt` | 5596 | `6bf37ca9b658da6399be9c8c07ecb58df7ff99a767bb763f6feb8dac3cb02f47` | 4197 | `a3bf47f844e3475a5729aff0a2df1204df73dc6475450b184062543d417815ac` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "155e6aa28e69ebee518818c902e849d1d21cd2662f50e684c802610a57c7bbca", "decoded_bytes": 6000, "decoded_sha256": "cfc703a05b82d72276c0a98dbc54e8eda668a7dd23c477bb0531d851d55932c1"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "903685157efabf48db843d67c216955ff497f03872a34ebe8d007074c2285c93", "decoded_bytes": 6000, "decoded_sha256": "b096acb87d22afba87b389e1e2624414d0929f87feb893a63ea0593a0fb3e12b"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "96610ba5691430f93364aae199b2e116a55c10d77b2fe0cc0806d1dcbb15c4b3", "decoded_bytes": 6000, "decoded_sha256": "50823003672dd73c3d0af007ca7f3ee2da5c4055724875d69f94d86099c75b60"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "db342f52cb875e72341971036f8f578875ee7d73607ce5a5a34431f0de05732b", "decoded_bytes": 6000, "decoded_sha256": "c37a0344de2b31ef5109d9d97887fca83ab152353f4611b24eecd66d24511048"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "e576cc8b2843f57303f41b4aaa0a9b6e9332852a79ebf32111ea8a4765001888", "decoded_bytes": 6000, "decoded_sha256": "8cbd2a1720c8e427414ebdd39631ae7cebb99ea93d187b8148b821af8c7d0687"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "648545f1a7686e2cdd4c5727f61fc7c90e79af87331745aab608b76aa514b99d", "decoded_bytes": 6000, "decoded_sha256": "a7e4d55793eb3859d32b7644d7e042b4265350fb4dc368a49b43f9617b01dccc"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "090cd9f76baa41a6450b65e21e2cece996cd9fd6e27d2654e98f0d5fa038eea5", "decoded_bytes": 6000, "decoded_sha256": "e429e8dc403d1ae4c499e65da16b26e1fb39a7c3ab7962e95b6280c33baa8dfa"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "98c8e23d01ea400ac1b0bab1658c4cd16afb9e84cd9da9162344278040d226a1", "decoded_bytes": 6000, "decoded_sha256": "2de0217dee11a79e669b8341137d3280c99a41f5b912e2a5562bb05832280245"}, {"part": "part09.txt", "chars": 8000, "text_sha256": "1e451fa672441f2c6c056a16f5928f7c97a71a475b9ed0f1b9c7ea087fbf7e06", "decoded_bytes": 6000, "decoded_sha256": "bb819592b6a543954c02ac4054041292b3cc1afa5472d3cba1ad169bddfbf2fb"}, {"part": "part10.txt", "chars": 8000, "text_sha256": "88690c89652aa839a4dc8970911eeb29536f86ed415ef1c48361e7d7d8ed6dae", "decoded_bytes": 6000, "decoded_sha256": "5c663994cb6d6c836bce72498a0b94aa4d4e131d236c2763720fd5e14bd96a58"}, {"part": "part11.txt", "chars": 5596, "text_sha256": "6bf37ca9b658da6399be9c8c07ecb58df7ff99a767bb763f6feb8dac3cb02f47", "decoded_bytes": 4197, "decoded_sha256": "a3bf47f844e3475a5729aff0a2df1204df73dc6475450b184062543d417815ac"}]
```

