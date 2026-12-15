# demand-docs-generate

根据需求说明、原型或已实现的功能，按业务模块编写独立的 Markdown 需求文档。支持补写已有功能，也可以只更新某一项需求。

## 安装

```bash
npx skills add QDyanbing/demand-docs-generate
```

## 使用

> 用 `$demand-docs-generate` 根据当前项目已实现的功能，按模块补齐需求文档，保存到 `docs/requirements/`。

> 用 `$demand-docs-generate` 更新「用户管理」中的授权规则，保留其他内容。

每个模块默认生成一份文档。文档直接说明业务规则，不引用其他资料，也不额外生成汇总页或索引。

## 输出格式

开头写页面布局、搜索和列表字段。每个操作单独成节，第一条写触发位置和交互方式。表单每个字段一行，如「角色名称（单行输入，必填，重名校验）」。编辑只补充与新增不同的限制。

- [角色管理](skills/demand-docs-generate/references/角色管理.md)展示权限配置、默认角色和成员授权。
- [用户管理](skills/demand-docs-generate/references/用户管理.md)展示联系方式必填条件、部门选择、账号状态和密码交付。
