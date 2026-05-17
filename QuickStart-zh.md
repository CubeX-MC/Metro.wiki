[English](QuickStart-en) | **中文**

# 快速开始

## 创建第一条线路

1. `/m line create line1 1号线`
2. `/m line setcolor line1 &9`
3. `/m line setterminus line1 东城总站方向`

## 创建停靠区

1. `/m stop create station1 中央车站`
2. 手持金锄头左/右键点击停靠区的两个对角点
3. `/m stop setcorners station1` — 应用选区
4. 站在红石铁轨上执行 `/m stop setpoint` — 设置停靠点
5. `/m line addstop line1 station1` — 将停靠区添加到线路

## 玩家使用

右键点击停靠区内的红石铁轨即可呼叫矿车并自动乘坐。

## 下一步

- 配置线路定价：参见[命令参考](Commands-zh)
- 设置矿车传送门：参见[命令参考](Commands-zh)
- 启用网页地图集成：参见[配置参考](Config-zh)
