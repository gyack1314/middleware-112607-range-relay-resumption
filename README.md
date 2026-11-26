# 大文件读取代理的分段恢复与响应一致性

范围采用从零开始的半开区间 [start,end)。ver 是不可变对象修订；source 的接入代次由 source 字符串模拟。text 为 ASCII 字节样本。ack 为下游已消费到的半开区间尾端。

## 输入消息

每个 JSONL 文件是一段独立输入记录。每行包括整数秒点 at、消息名称 kind 与对象 record。at 代表中间件收到消息的时刻，同一秒内按行序提交。业务时间和对应回执引用写在 record 中。

- **setup**　buffer 是可保留的真实字节上限。
- **read**　reader/object/start/end，可带 ver 或续传 from_ack。
- **fetch**　id 表示向 source 实际发出 object/ver/start/end。
- **response**　id、ver 与 total；partial 附 start/end/text，full 附全量 text，missing 说明具体错误。
- **ack**　reader/through 为消费确认。
- **close**　reader 离开。
- **down**　source 不再供给。
- **restart**　代理重启。
- **inspect**　查看 reader 或缓冲。

## 示例

- old-prefix-and-wrong-revision.jsonl
- overlap-held-by-second-reader.jsonl

## 读取演练资料

运行环境为 Python 3.11，只使用标准库。在根目录运行以下命令可核对文件格式及读取接口。

    python3 scenario_reader.py examples
    python3 -m unittest discover -v

资料读取器会按文件统计各类参与方消息的数量。演练记录只描述各参与方交给系统的输入。
