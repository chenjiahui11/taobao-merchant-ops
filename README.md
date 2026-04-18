# taobao-merchant-ops

淘宝商家运营自动化客户运行包。

## 版本

**1.0.8**

## 功能

- **数据抓取**：自动登录生意参谋，导出 Excel 报表
- **数据解析**：按指标模板计算核心数据（销售额/访客/转化率/客单价等）
- **店铺巡检**：检查前台页面、评价问大家、后台提醒、客服对话、发货时效

## 安装

```bash
# 1. 安装依赖
cd scripts
python install.py

# 2. 激活卡密（首次运行）
python run_taobao_merchant_ops.py --card-key "你的卡密"

# 3. 开始运行
python run_taobao_merchant_ops.py
```

## 购买卡密

| 类型 | 价格 | 链接 |
|------|------|------|
| 日卡 | 9.9元 | https://www.zhufaka.cn/item/tgcsid |
| 月卡 | 399元 | https://www.zhufaka.cn/item/i6wfue |
| 年卡 | 3500元 | https://www.zhufaka.cn/item/x8ancz |
| 定制 | 联系 | 微信 CChenJ_ |

## 常用命令

```bash
# 只跑数据抓取
python scripts/run_taobao_merchant_ops.py --skip-inspection

# 只跑巡检
python scripts/run_taobao_merchant_ops.py --skip-capture --skip-parse

# 查看机器码
python scripts/run_taobao_merchant_ops.py --show-machine-id

# 查看授权状态
python scripts/run_taobao_merchant_ops.py --license-status

# 运行环境自检
python scripts/run_taobao_merchant_ops.py --doctor
```

## 注意事项

- 卡密与机器指纹绑定，换电脑需重新激活
- 首次运行前需安装 Python 依赖和 Playwright 浏览器
- 本工具仅供运营数据参考，不构成运营建议

## 目录结构

```
taobao-merchant-ops/
├── scripts/
│   ├── rpa_from_yingdao.py       # 数据抓取脚本
│   ├── shop_inspection_*.py      # 店铺巡检脚本
│   ├── parse_taobao_report.py    # 数据解析脚本
│   ├── install.py                # 依赖安装
│   ├── run_taobao_merchant_ops.py # 主入口
│   ├── license_gate.py           # 授权验证
│   └── ...
├── mapping.final.json            # Excel字段映射
├── settings.json                 # 配置文件
└── SKILL.md                     # 完整使用说明
```
