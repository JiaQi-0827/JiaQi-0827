# 树形节点对比 Status 显示问题分析与解决方案

## 问题描述
在勾选树形节点后，右侧面板对比数据时，el-progress 组件的 status 属性没有正确生效。

## 问题分析

### 1. 原始代码问题

从截图中的代码可以看出以下问题：

```javascript
const getStatus = (data, index) => {
  if(comparBaseInfo.value.length!==2) return '';
  const [leftPlan, rightPlan] = comparBaseInfo.value;
  const leftNode = leftPlan.zdlhx.find((n) => n.indexId == data.indexId);
  const rightNode = rightPlan.zdlhx.find((n) => n.indexId == data.indexId);
  if (!leftNode || !rightNode) return "";
  if (index == 0 && leftNode.indexValue < rightNode.indexValue)
    return "warning";
  if (index == 1 && rightNode.indexValue < leftNode.indexValue)
    return "warning";
  return "";
};
```

#### 主要问题：

1. **返回空字符串**：当条件不满足时，函数返回空字符串 `""`，这不是 el-progress 的有效 status 值。

2. **浅层查找**：使用 `find` 方法只能查找 `zdlhx` 数组的第一层，无法查找嵌套的子节点。

3. **状态值不完整**：只返回 `"warning"` 或空字符串，没有返回 `"success"` 或 `"exception"` 等其他有效状态。

### 2. el-progress 组件的 status 属性

el-progress 组件的 status 属性接受以下值：
- `success`：成功状态（绿色）
- `exception`：异常状态（红色）
- `warning`：警告状态（橙色）
- 不设置或空值：默认状态（蓝色）

## 解决方案

### 1. 修复 getStatus 函数

```javascript
// 改进后的 getStatus 方法
getStatus(data, index) {
  // 确保数据有效
  if (!this.comparBaseInfo.value || this.comparBaseInfo.value.length !== 2) {
    return null; // 返回 null 而不是空字符串
  }
  
  const [leftPlan, rightPlan] = this.comparBaseInfo.value;
  
  // 递归查找节点
  const findNodeById = (tree, targetId) => {
    if (!tree || !Array.isArray(tree)) return null;
    
    for (let node of tree) {
      if (node.indexId === targetId) {
        return node;
      }
      if (node.children && node.children.length > 0) {
        const found = findNodeById(node.children, targetId);
        if (found) return found;
      }
    }
    return null;
  };
  
  // 查找对应节点
  const leftNode = findNodeById(leftPlan.zdlhx, data.indexId);
  const rightNode = findNodeById(rightPlan.zdlhx, data.indexId);
  
  if (!leftNode || !rightNode) {
    return null;
  }
  
  // 比较逻辑
  const leftValue = parseFloat(leftNode.indexValue) || 0;
  const rightValue = parseFloat(rightNode.indexValue) || 0;
  
  // 根据 index 和值的比较返回适当的状态
  if (index === 0) {
    // 左侧数据
    if (leftValue < rightValue) {
      return 'warning'; // 左边小于右边，警告
    } else if (leftValue > rightValue) {
      return 'success'; // 左边大于右边，成功
    }
  } else if (index === 1) {
    // 右侧数据
    if (rightValue < leftValue) {
      return 'warning'; // 右边小于左边，警告
    } else if (rightValue > leftValue) {
      return 'success'; // 右边大于左边，成功
    }
  }
  
  return null; // 相等时返回默认状态
}
```

### 2. 优化建议

1. **添加更多状态**：
```javascript
getStatus(data, index) {
  // ... 前面的代码保持不变
  
  const difference = Math.abs(leftValue - rightValue);
  const threshold = 10; // 设置一个阈值
  
  if (index === 0) {
    if (leftValue < rightValue) {
      return difference > threshold ? 'exception' : 'warning';
    } else if (leftValue > rightValue) {
      return 'success';
    }
  }
  // ...
}
```

2. **添加调试日志**：
```javascript
getStatus(data, index) {
  console.log('getStatus called:', { 
    dataId: data.indexId, 
    index, 
    dataValue: data.indexValue 
  });
  
  // ... 其余代码
  
  const result = /* 计算的状态 */;
  console.log('getStatus result:', result);
  return result;
}
```

3. **使用计算属性缓存**：
```javascript
computed: {
  statusMap() {
    const map = new Map();
    if (this.comparBaseInfo.value?.length === 2) {
      // 预先计算所有节点的状态
      // 存储在 Map 中以提高性能
    }
    return map;
  }
}
```

## 测试验证

1. 确保 `comparBaseInfo.value` 数据结构正确
2. 检查 `indexId` 在数据中是唯一的
3. 验证 `indexValue` 是数字类型
4. 在浏览器开发者工具中检查 el-progress 组件是否正确接收到 status 属性

## 总结

主要修复点：
1. 使用递归查找支持嵌套节点
2. 返回有效的 status 值而不是空字符串
3. 添加更完整的比较逻辑
4. 改善错误处理