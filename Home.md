# onr-react-ui

## 常見問題

### 使用 `@onr/core` module 的 useApp() 或是 App.getInstance() 會是空的

- Root Cause: 大部分的原因是因為你的 `@onr/core` 版本不一致導致他有多個 instance
- Solution: 使用同一個 `@onr/core` 版本，並記得要在 package.json 中只放到 peerDependencies 與 devDependencies.