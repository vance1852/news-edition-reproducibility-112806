# 外站资料包的可复现编译与缓存归因

fixtures/program.txt 是交接的源文本。fixtures/scenario.json 保存编制条件、目标和演练记录。所有媒体内容、人物编号及播出端均为本地合成资料。

## 资料约定

清单以 UTF-8 保存，其排版允许 CRLF 或 LF。素材是原始字节，资料表记录逻辑键、物理站和相对文件。previous 中的选择和缺席记录是旧缓存的输入凭据。events 中的期次是替换或添加之后取得的输入事实。

## 读取资料

使用 Node.js 24.22.2 和 JavaScript ESM，依赖为 Node.js 标准库。在根目录执行 `node --test` 核对和读取交换资料。运行 `node bundle.mjs` 查看源字节数和场景字段，或传入另一份同结构目录。manifest.json 保存源文本及场景文件的 SHA-256。
