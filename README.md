# 比分入口 WAF 分批生效

比赛站点的边缘代理分别记录托管规则行为、切换回执与维护人员批准的例外。

资料由本地演练端按送达顺序输出，来源角色和字段含义见 `fixtures/contract.json`。这些是合成记录。业务时间来自记录中的时刻或区间。游标仅说明记录何时交到值班方，同一来源迟送的见证仍需保留其原有时间和范围。

## 读取值班记录

Python 3.11.2 已包含所用标准库。进入项目目录即可查看前五条记录和运行回放测试。

```bash
python3 replay.py --limit 5
python3 -m unittest discover -s tests -v
````

响应是 UTF-8 JSON 对象。顶层 `after` 是下一次读取使用的游标，`remaining` 是未读的记录数。`records` 中每条包含 `cursor`、`kind`、`origin`、`ref` 和 `data`。`ref` 是本份演练资料内的稳定引用。可用 `--after` 继续读，起点为 0，重复读取同一页会返回相同记录，不改变资料。

## 数据约定

业务把 current-score 和 legacy-score 都列作成绩入口的必需对照。演练可配置按窗口检查的覆盖和误阻断阈值。样本只有业务标签和本机观测字段，无攻击载荷或真实规则代码。
