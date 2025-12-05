<template>
  <div class="report-display">
    <!-- 数据概览卡片 -->
    <div class="overview-cards">
      <el-card class="overview-card">
        <div class="card-content">
          <div class="card-icon card-icon-income">
            <el-icon><Wallet /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-label">总收入</div>
            <div class="card-value income">¥{{ formatNumber(reportData.total_income) }}</div>
            <div v-if="reportData.comparison" class="card-comparison">
              <span :class="reportData.comparison.income_change >= 0 ? 'increase' : 'decrease'">
                {{ reportData.comparison.income_change >= 0 ? '+' : '' }}{{ reportData.comparison.income_change.toFixed(1) }}%
              </span>
              <span class="compared-period">vs {{ reportData.comparison.period }}</span>
            </div>
          </div>
        </div>
      </el-card>

      <el-card class="overview-card">
        <div class="card-content">
          <div class="card-icon card-icon-expense">
            <el-icon><ArrowDown /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-label">总支出</div>
            <div class="card-value expense">¥{{ formatNumber(reportData.total_expense) }}</div>
            <div v-if="reportData.comparison" class="card-comparison">
              <span :class="reportData.comparison.expense_change >= 0 ? 'increase' : 'decrease'">
                {{ reportData.comparison.expense_change >= 0 ? '+' : '' }}{{ reportData.comparison.expense_change.toFixed(1) }}%
              </span>
              <span class="compared-period">vs {{ reportData.comparison.period }}</span>
            </div>
          </div>
        </div>
      </el-card>

      <el-card class="overview-card">
        <div class="card-content">
          <div class="card-icon card-icon-balance">
            <el-icon><Money /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-label">余额</div>
            <div class="card-value balance">¥{{ formatNumber(reportData.balance) }}</div>
            <div v-if="reportData.comparison" class="card-comparison">
              <span :class="reportData.comparison.balance_change >= 0 ? 'increase' : 'decrease'">
                {{ reportData.comparison.balance_change >= 0 ? '+' : '' }}{{ reportData.comparison.balance_change.toFixed(1) }}%
              </span>
              <span class="compared-period">vs {{ reportData.comparison.period }}</span>
            </div>
          </div>
        </div>
      </el-card>

      <el-card class="overview-card">
        <div class="card-content">
          <div class="card-icon card-icon-transactions">
            <el-icon><List /></el-icon>
          </div>
          <div class="card-info">
            <div class="card-label">交易类型数</div>
            <div class="card-value transactions">{{ reportData.transaction_count }}</div>
          </div>
        </div>
      </el-card>
    </div>

    <!-- 图表区域 -->
    <div class="charts-container">
      <!-- 收入分类饼图 -->
      <el-card class="chart-card">
        <template #header>
          <span>收入分类占比</span>
        </template>
        <div class="chart-wrapper">
          <v-chart :option="incomePieOption" autoresize />
        </div>
      </el-card>

      <!-- 支出分类饼图 -->
      <el-card class="chart-card">
        <template #header>
          <span>支出分类占比</span>
        </template>
        <div class="chart-wrapper">
          <v-chart :option="expensePieOption" autoresize />
        </div>
      </el-card>
    </div>

    <!-- 分类详情表格 -->
    <el-card class="details-card">
      <template #header>
        <span>分类详情</span>
      </template>
      <el-table :data="categoryDetails" stripe>
        <el-table-column prop="category" label="分类" width="120" align="center" />
        <el-table-column prop="income" label="收入" width="150" align="right">
          <template #default="scope">
            <span class="income">¥{{ formatNumber(scope.row.income) }}</span>
          </template>
        </el-table-column>
        <el-table-column prop="expense" label="支出" width="150" align="right">
          <template #default="scope">
            <span class="expense">¥{{ formatNumber(scope.row.expense) }}</span>
          </template>
        </el-table-column>
        <el-table-column prop="count" label="交易类型数" width="120" align="center" />
        <el-table-column prop="income_percentage" label="收入占比" width="120" align="center">
          <template #default="scope">
            <span v-if="scope.row.income_percentage > 0">{{ scope.row.income_percentage.toFixed(1) }}%</span>
            <span v-else>-</span>
          </template>
        </el-table-column>
        <el-table-column prop="expense_percentage" label="支出占比" width="120" align="center">
          <template #default="scope">
            <span v-if="scope.row.expense_percentage > 0">{{ scope.row.expense_percentage.toFixed(1) }}%</span>
            <span v-else>-</span>
          </template>
        </el-table-column>
      </el-table>
    </el-card>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import VChart from 'vue-echarts'
import * as ElIcons from '@element-plus/icons-vue';

// 打印所有可用图标名称
console.log('Element Plus Icons:', Object.keys(ElIcons));

// 选择合适的图标
const { Wallet, Money, List, ArrowDown } = ElIcons;

const props = defineProps({
  reportData: {
    type: Object,
    required: true
  }
})

// 格式化数字，添加千分位分隔符
const formatNumber = (number) => {
  if (number === null || number === undefined) return 0
  return number.toString().replace(/\B(?=(\d{3})+(?!\d))/g, ',')
}

// 转换分类统计数据为表格所需的格式
const categoryDetails = computed(() => {
  if (!props.reportData.categories) return []
  
  return Object.entries(props.reportData.categories).map(([category, stats]) => ({
    category,
    income: stats.income || 0,
    expense: stats.expense || 0,
    count: stats.count || 0,
    income_percentage: stats.income_percentage || 0,
    expense_percentage: stats.expense_percentage || 0
  }))
})

// 收入分类饼图配置
const incomePieOption = computed(() => {
  const incomeCategories = categoryDetails.value.filter(item => item.income > 0)
  
  return {
    tooltip: {
      trigger: 'item'
    },
    series: [
      {
        name: '收入',
        type: 'pie',
        radius: ['40%', '70%'],
        avoidLabelOverlap: false,
        itemStyle: {
          borderRadius: 10,
          borderColor: '#fff',
          borderWidth: 2
        },
        label: {
          show: false,
          position: 'center'
        },
        emphasis: {
          label: {
            show: true,
            fontSize: 20,
            fontWeight: 'bold'
          }
        },
        labelLine: {
          show: false
        },
        data: incomeCategories.map(item => ({
          value: item.income,
          name: `${item.category} (${item.income_percentage.toFixed(1)}%)`
        }))
      }
    ]
  }
})

// 支出分类饼图配置
const expensePieOption = computed(() => {
  const expenseCategories = categoryDetails.value.filter(item => item.expense > 0)
  
  return {
    tooltip: {
      trigger: 'item'
    },
    series: [
      {
        name: '支出',
        type: 'pie',
        radius: ['40%', '70%'],
        avoidLabelOverlap: false,
        itemStyle: {
          borderRadius: 10,
          borderColor: '#fff',
          borderWidth: 2
        },
        label: {
          show: false,
          position: 'center'
        },
        emphasis: {
          label: {
            show: true,
            fontSize: 20,
            fontWeight: 'bold'
          }
        },
        labelLine: {
          show: false
        },
        data: expenseCategories.map(item => ({
          value: item.expense,
          name: `${item.category} (${item.expense_percentage.toFixed(1)}%)`
        }))
      }
    ]
  }
})
</script>

<style scoped>
.report-display {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

/* 概览卡片 */
.overview-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.overview-card {
  height: 100%;
  transition: all 0.3s ease;
}

.overview-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}

.card-content {
  display: flex;
  align-items: center;
  gap: 15px;
}

.card-icon {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
}

.card-icon-income {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: #fff;
}

.card-icon-expense {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  color: #fff;
}

.card-icon-balance {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
  color: #fff;
}

.card-icon-transactions {
  background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
  color: #fff;
}

.card-info {
  flex: 1;
}

.card-label {
  font-size: 14px;
  color: #606266;
  margin-bottom: 5px;
}

.card-value {
  font-size: 24px;
  font-weight: bold;
}

.card-value.income {
  color: #67c23a;
}

.card-value.expense {
  color: #f56c6c;
}

.card-value.balance {
  color: #409eff;
}

.card-value.transactions {
  color: #e6a23c;
}

/* 对比数据 */
.card-comparison {
  display: flex;
  align-items: center;
  gap: 5px;
  margin-top: 5px;
  font-size: 12px;
}

.card-comparison .increase {
  color: #67c23a;
}

.card-comparison .decrease {
  color: #f56c6c;
}

.card-comparison .compared-period {
  color: #909399;
}

/* 图表区域 */
.charts-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.chart-card {
  height: 100%;
}

.chart-wrapper {
  height: 300px;
}

/* 详情表格 */
.details-card {
  width: 100%;
}

.income {
  color: #67c23a;
  font-weight: bold;
}

.expense {
  color: #f56c6c;
  font-weight: bold;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .report-display {
    padding: 10px;
  }
  
  .overview-cards {
    grid-template-columns: 1fr;
  }
  
  .charts-container {
    grid-template-columns: 1fr;
  }
  
  .chart-wrapper {
    height: 250px;
  }
}
</style>