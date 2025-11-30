TG 到 QQ 和 QQ 到 TG 的逻辑确实有很大区别，主要体现在数据流向和协议差异上：

## 1. QQ -> TG (我们刚刚修好的部分)
流程：NapCat (QQ) -> Q2TG -> GramJS (TG)
关键点：
QQ 的语音是 SILK 格式（伪装成 .amr）。
TG 需要 OGG/Opus 格式才能作为语音消息播放。
处理：我们需要自己解码 SILK -> OGG，然后传给 GramJS。
GramJS：只接受 file 参数，会自动识别 OGG 为语音。

## 2. TG -> QQ (正在修的部分)
流程：GramJS (TG) -> Q2TG -> NapCat (QQ)
关键点：
TG 的语音是 OGG/Opus 格式。
QQ 需要 SILK 格式才能作为语音播放。

## 处理：
从 TG 下载 OGG 文件（得到 Buffer）。
将 OGG 编码为 SILK（得到 Buffer）。
将 SILK Buffer 保存为临时文件（因为 NapCat 可能不直接支持 Buffer）。
将文件路径传给 NapCat。
NapCat：需要正确的文件路径或 URL。

## 主要差异
转码方向相反：
QQ->TG: SILK -> OGG
TG->QQ: OGG -> SILK

## 库的限制：
GramJS (TG 客户端) 比较灵活，支持 Buffer 或文件路径。
NapCat (QQ 客户端) 对参数要求较严，通常需要文件路径或 URL，对 Buffer 支持可能有限（这就是为什么我们要把 Buffer 存成文件的原因）。

## 消息结构：
TG 的消息结构很复杂（Media, Document, Attributes），需要仔细解析。
QQ 的消息结构相对扁平（CQ码或 JSON 数组）。
目前的卡点在于 TG -> QQ 的最后一步：我们拿到了 SILK Buffer，但在传给 NapCat 之前，似乎出了点问题（可能是 Buffer 没正确转成文件路径，或者 NapCat 内部处理出错）。