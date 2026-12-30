# wang-base64

[English](README.md) | 简体中文

- Encode/EncodeUrlSafe/EncodeUnpaddedUrlSafe 编码 UTF-8 文本；对应 Decode 接口严格验证解码后 UTF-8，无效时不替换字符、不返回部分文本。
- 对应 EncodeBytes/DecodeBytes、URL-safe 与未填充版本处理原始字节，解码直接返回内置 BaseEnc.Decoded（ok/code/at/data），不重复实现或复制编解码器。
- 明确选择标准或 URL-safe 字母表、填充或未填充；拒绝空白、非规范填充位及隐式回退。解码输出上限16,777,216字节。
- 文本结果 Ok/Code/At/Text：wire 错误 At 为输入字节索引，invalid_utf8 为已解码字节索引，失败文本为空；IsValid 系列仅校验 wire 规范，与 UTF-8 合法性无关。

消费者使用 PascalCase 依赖名及 import `Base64`，发行包名不变。main 0.2.0 更正旧 API/非法输入；历史标签不变。实际 CWANG=0 严格编译器 19f2689062bb 检查根、测试与 smoke，VM 7/7，没有新增原生/跨平台承诺。
