<template>
  <div>
    <!-- 树形结构对比示例 -->
    <el-row>
      <el-col :span="12">
        <el-card>
          <div slot="header">左侧树形数据</div>
          <el-tree
            ref="leftTree"
            :data="leftTreeData"
            :props="defaultProps"
            node-key="id"
            show-checkbox
            @check="handleLeftCheck"
          />
        </el-card>
      </el-col>
      
      <el-col :span="12">
        <el-card>
          <div slot="header">右侧对比面板</div>
          <div v-for="(item, planIndex) in comparBaseInfo" :key="item.zzl1Id">
            <div class="card-tree">
              <div style="margin: 14px 0; font-weight: 600">
                {{ item.zzl1Name }}
              </div>
              <div class="card-head">...</div>
              <el-tree
                class="radarChart-tree"
                :data="item.zdlhx"
                :props="defaultsProps"
                node-key="id"
                default-expand-all
                :expand-on-click-node="false"
              >
                <template #default="{ node, data }">
                  <div class="tree-content">
                    <div>{{ data.indicatorName }}</div>
                    <div class="content-progress">
                      <el-progress
                        :percentage="data.indexValue"
                        :status="getStatus(data, planIndex)"
                        :stroke-width="8"
                      />
                      <span>{{ data.indexValue }}</span>
                    </div>
                  </div>
                </template>
              </el-tree>
            </div>
          </div>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script>
export default {
  name: 'TreeComparison',
  data() {
    return {
      leftTreeData: [],
      rightTreeData: [],
      comparBaseInfo: {
        value: [] // 包含左右两个计划的数据
      },
      defaultProps: {
        label: 'indicatorName',
        children: 'children'
      },
      defaultsProps: {
        label: 'indicatorName', 
        children: 'children'
      }
    };
  },
  
  methods: {
    // 修复后的 getStatus 方法
    getStatus(data, index) {
      // 确保 comparBaseInfo.value 存在且长度为2
      if (!this.comparBaseInfo.value || this.comparBaseInfo.value.length !== 2) {
        return '';
      }
      
      const [leftPlan, rightPlan] = this.comparBaseInfo.value;
      
      // 使用递归查找节点的方法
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
      
      // 查找左右节点
      const leftNode = findNodeById(leftPlan.zdlhx, data.indexId);
      const rightNode = findNodeById(rightPlan.zdlhx, data.indexId);
      
      // 如果任一节点未找到，返回空
      if (!leftNode || !rightNode) {
        return '';
      }
      
      // 根据 index 决定比较逻辑
      if (index === 0 && leftNode.indexValue < rightNode.indexValue) {
        return 'warning'; // 左边值小于右边，显示警告
      }
      
      if (index === 1 && rightNode.indexValue < leftNode.indexValue) {
        return 'warning'; // 右边值小于左边，显示警告
      }
      
      return 'success'; // 默认返回 success 而不是空字符串
    },
    
    // 处理左侧树勾选
    handleLeftCheck(data, checked) {
      // 处理勾选逻辑
      console.log('Checked nodes:', checked.checkedNodes);
      // 更新 comparBaseInfo 数据
      this.updateComparBaseInfo(checked.checkedNodes);
    },
    
    // 更新对比数据
    updateComparBaseInfo(checkedNodes) {
      // 这里实现更新逻辑
      // 示例：从勾选的节点中提取数据到 comparBaseInfo
    }
  },
  
  mounted() {
    // 初始化数据
    this.initTreeData();
  },
  
  methods: {
    initTreeData() {
      // 模拟数据初始化
      this.leftTreeData = [
        {
          id: '1',
          indicatorName: '指标1',
          indexId: 'idx1',
          indexValue: 75,
          children: [
            {
              id: '1-1',
              indicatorName: '子指标1-1',
              indexId: 'idx1-1',
              indexValue: 80
            }
          ]
        }
      ];
      
      // 模拟对比数据
      this.comparBaseInfo.value = [
        {
          zzl1Id: 'plan1',
          zzl1Name: '计划1',
          zdlhx: [
            {
              id: '1',
              indicatorName: '指标1',
              indexId: 'idx1',
              indexValue: 75,
              children: []
            }
          ]
        },
        {
          zzl1Id: 'plan2', 
          zzl1Name: '计划2',
          zdlhx: [
            {
              id: '1',
              indicatorName: '指标1',
              indexId: 'idx1',
              indexValue: 85,
              children: []
            }
          ]
        }
      ];
    }
  }
};
</script>

<style scoped>
.card-tree {
  margin-bottom: 20px;
  padding: 10px;
  border: 1px solid #eee;
}

.tree-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
}

.content-progress {
  display: flex;
  align-items: center;
  gap: 10px;
}

.el-progress {
  width: 200px;
}
</style>
</template>