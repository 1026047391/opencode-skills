---
name: testing
description: 测试技能，包含单元测试、集成测试、端到端测试的最佳实践和工具使用
license: MIT
compatibility: opencode
metadata:
  audience: 测试工程师和开发者
  framework: Jest, Mocha, Cypress, Selenium
  language: JavaScript, TypeScript, Python
---

## 我能做什么
- 编写和执行单元测试
- 设计和实现集成测试
- 创建端到端测试场景
- 实现测试覆盖率分析
- 配置测试环境和测试数据
- 实现测试自动化
- 性能测试和压力测试
- 安全测试和漏洞扫描

## 何时使用我
当需要处理以下任务时使用我：
- 为新功能编写测试用例
- 优化现有测试套件
- 实现测试自动化流程
- 配置CI/CD中的测试步骤
- 分析测试覆盖率报告
- 调试和修复失败的测试
- 实现测试数据管理
- 设计测试策略和计划

## 代码规范
- 遵循AAA模式（Arrange、Act、Assert）
- 使用描述性的测试名称
- 每个测试只测试一个功能点
- 使用模拟和存根隔离依赖
- 测试边界条件和异常情况
- 保持测试独立性和可重复性
- 编写快速执行的测试

## 常用命令
```bash
# 运行所有测试
npm test 或 pytest

# 运行特定测试文件
npm test -- --testPathPattern=filename 或 pytest test_filename.py

# 生成测试覆盖率报告
npm test -- --coverage 或 pytest --cov=src

# 运行端到端测试
npm run test:e2e 或 cypress run

# 监视模式运行测试
npm test -- --watch 或 pytest --watch
```

## 最佳实践
1. 测试金字塔（单元测试 > 集成测试 > 端到端测试）
2. 使用测试替身（Mock、Stub、Spy）
3. 测试驱动开发（TDD）
4. 行为驱动开发（BDD）
5. 使用快照测试验证UI组件
6. 实现测试数据工厂
7. 使用并行测试提高执行速度