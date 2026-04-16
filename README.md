# world.execute(me);

## 项目来源

- **原项目地址**: [UM7lab/world.execute.me.html](https://github.com/UM7lab/world.execute.me.html?tab=readme-ov-file)
- **原作者**: UM7lab

## 本项目说明

本仓库基于原项目进行了功能扩展尝试。

### 主要变动
- **功能扩展**：尝试在乐曲结尾（约 205 秒）加入计数器重置和音频重置逻辑
- **自动回归**：使项目在播放结束后自动回归至初始状态：
  ```text
  world.execute(me);
  Click to run_
  ```
  实现无限循环播放体验
- **结构优化**：清理了冗余的 `src` 目录，核心代码位于 `world.execute.me.html-main/` 目录下
