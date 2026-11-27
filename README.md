# Ansible Linux Ops Demo

一个单 Playbook 的 Ansible 运维示例，包含：

- 批量巡检：采集磁盘、内存和负载状态，并在控制端生成每台主机的报告。
- 主机管理：安装 Nginx、chrony，并启动时间同步服务。
- 批量部署：使用版本目录和 `current` 软链接发布静态页面。
- 配置分发：下发 Nginx 配置并在配置变化后 reload。
- 任务编排：通过 `serial: 1`、`max_fail_percentage: 0` 和健康检查控制发布批次。

## 使用

先修改 `inventory.ini` 中的服务器地址和 SSH 用户。

```bash
# 只巡检
ansible-playbook -i inventory.ini site.yml --tags inspect

# 只做主机基线
ansible-playbook -i inventory.ini site.yml --tags baseline

# 部署并分发配置
ansible-playbook -i inventory.ini site.yml --tags deploy,config

# 全部执行
ansible-playbook -i inventory.ini site.yml
```

## 说明

- 目标主机需要支持 SSH 登录、sudo 和 systemd。
- 示例使用 `192.0.2.0/24` 测试网段，执行前必须替换。
- Nginx 监听 `8080`，健康检查地址为 `/health`。

