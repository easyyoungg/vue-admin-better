<template>
  <div class="user-charts-container">
    <el-collapse v-model="activeNames" accordion>
      <el-collapse-item title="用户数据看板" name="1">
        <div class="charts-wrapper">
          <!-- 用户活跃度趋势图 -->
          <div class="chart-item">
            <div class="chart-title">用户活跃度趋势图</div>
            <div ref="activeChartRef" class="chart-container"></div>
          </div>
          
          <!-- 用户角色分布饼图 -->
          <div class="chart-item">
            <div class="chart-title">用户角色分布</div>
            <div ref="roleChartRef" class="chart-container"></div>
          </div>
          
          <!-- 地域访问热力图 -->
          <div class="chart-item">
            <div class="chart-title">地域访问热力图</div>
            <div ref="regionChartRef" class="chart-container"></div>
          </div>
        </div>
      </el-collapse-item>
    </el-collapse>
    
    <!-- 角色用户列表弹窗 -->
    <el-dialog :title="roleDialogTitle" :visible.sync="roleDialogVisible" width="800px">
      <el-table :data="roleUserList" border stripe>
        <el-table-column prop="username" label="用户名" width="150" />
        <el-table-column prop="email" label="邮箱" width="250" />
        <el-table-column prop="role" label="角色" width="100" />
        <el-table-column prop="lastLoginTime" label="最后登录时间" width="200" />
      </el-table>
      <div slot="footer" class="dialog-footer">
        <el-button @click="roleDialogVisible = false">关 闭</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
import * as echarts from 'echarts'
import Mock from 'mockjs'
import { getList } from '@/api/userManagement'

export default {
  name: 'UserCharts',
  data() {
    return {
      activeNames: ['1'],
      activeChart: null,
      roleChart: null,
      regionChart: null,
      roleDialogVisible: false,
      roleDialogTitle: '',
      roleUserList: [],
      chartData: {
        activeUsers: [],
        roleDistribution: [],
        regionData: []
      },
      loading: true
    }
  },
  mounted() {
    // 延迟加载图表，避免页面初始加载卡顿
    setTimeout(() => {
      this.initCharts()
    }, 300)
    
    // 监听窗口大小变化，实现响应式
    window.addEventListener('resize', this.handleResize)
  },
  beforeDestroy() {
    // 销毁图表实例
    if (this.activeChart) {
      this.activeChart.dispose()
    }
    if (this.roleChart) {
      this.roleChart.dispose()
    }
    if (this.regionChart) {
      this.regionChart.dispose()
    }
    
    // 移除窗口大小变化监听
    window.removeEventListener('resize', this.handleResize)
  },
  methods: {
    // 初始化图表
    async initCharts() {
      try {
        this.loading = true
        // 模拟接口请求获取数据
        const data = await this.fetchChartData()
        this.chartData = data
        
        // 初始化各个图表
        this.initActiveChart()
        this.initRoleChart()
        this.initRegionChart()
        
        this.loading = false
      } catch (error) {
        console.error('图表数据加载失败:', error)
        this.loading = false
      }
    },
    
    // 模拟接口请求
    fetchChartData() {
      return new Promise((resolve) => {
        // 生成近30天的日期
        const dates = []
        const today = new Date()
        for (let i = 29; i >= 0; i--) {
          const date = new Date(today)
          date.setDate(today.getDate() - i)
          const year = date.getFullYear()
          const month = String(date.getMonth() + 1).padStart(2, '0')
          const day = String(date.getDate()).padStart(2, '0')
          dates.push(`${year}-${month}-${day}`)
        }
        
        // 生成模拟数据
        const data = Mock.mock({
          'activeUsers|30': dates.map(date => ({
            date,
            'count|100-500': 1
          })),
          'roleDistribution': [
            { name: '管理员', 'value|10-50': 1 },
            { name: '普通用户', 'value|50-200': 1 }
          ],
          'regionData|10-20': [
            {
              'name|1': ['北京市', '上海市', '广东省', '江苏省', '浙江省', '山东省', '河南省', '四川省', '湖北省', '湖南省', '河北省', '安徽省', '福建省', '陕西省', '辽宁省', '黑龙江省', '广西壮族自治区', '云南省', '江西省', '山西省'],
              'value|10-100': 1
            }
          ]
        })
        
        // 去重地域数据
        const uniqueRegions = []
        const regionNames = new Set()
        data.regionData.forEach(region => {
          if (!regionNames.has(region.name)) {
            regionNames.add(region.name)
            uniqueRegions.push(region)
          }
        })
        data.regionData = uniqueRegions
        
        resolve(data)
      })
    },
    
    // 初始化用户活跃度趋势图
    initActiveChart() {
      this.activeChart = echarts.init(this.$refs.activeChartRef)
      
      const option = {
        tooltip: {
          trigger: 'axis',
          formatter: '{b}: {c}人'
        },
        grid: {
          left: '3%',
          right: '4%',
          bottom: '3%',
          containLabel: true
        },
        toolbox: {
          feature: {
            dataZoom: {
              yAxisIndex: 'none'
            },
            restore: {},
            saveAsImage: {}
          }
        },
        xAxis: {
          type: 'category',
          boundaryGap: false,
          data: this.chartData.activeUsers.map(item => item.date)
        },
        yAxis: {
          type: 'value',
          name: '用户数'
        },
        dataZoom: [
          {
            type: 'inside',
            start: 0,
            end: 100
          },
          {
            start: 0,
            end: 100
          }
        ],
        series: [
          {
            name: '登录用户数',
            type: 'line',
            smooth: true,
            symbol: 'circle',
            symbolSize: 6,
            lineStyle: {
              width: 3
            },
            itemStyle: {
              color: '#409EFF'
            },
            areaStyle: {
              color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
                { offset: 0, color: 'rgba(64, 158, 255, 0.3)' },
                { offset: 1, color: 'rgba(64, 158, 255, 0.1)' }
              ])
            },
            data: this.chartData.activeUsers.map(item => item.count)
          }
        ]
      }
      
      this.activeChart.setOption(option)
    },
    
    // 初始化用户角色分布饼图
    initRoleChart() {
      this.roleChart = echarts.init(this.$refs.roleChartRef)
      
      const option = {
        tooltip: {
          trigger: 'item',
          formatter: '{b}: {c}人 ({d}%)'
        },
        legend: {
          orient: 'vertical',
          right: 10,
          top: 'center'
        },
        series: [
          {
            name: '角色分布',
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
            data: this.chartData.roleDistribution
          }
        ]
      }
      
      this.roleChart.setOption(option)
      
      // 监听饼图点击事件
      this.roleChart.on('click', (params) => {
        this.showRoleUserList(params.name)
      })
    },
    
    // 初始化地域访问热力图
    initRegionChart() {
      this.regionChart = echarts.init(this.$refs.regionChartRef)
      
      const option = {
        tooltip: {
          trigger: 'item',
          formatter: '{b}: {c}次'
        },
        visualMap: {
          type: 'piecewise',
          pieces: [
            { min: 80 },
            { min: 60, max: 79 },
            { min: 40, max: 59 },
            { min: 20, max: 39 },
            { max: 19 }
          ],
          color: ['#FF5722', '#FF9800', '#FFC107', '#FFEB3B', '#CDDC39']
        },
        series: [
          {
            name: '访问量',
            type: 'map',
            map: 'china',
            roam: false,
            label: {
              show: true,
              fontSize: 10
            },
            emphasis: {
              label: {
                show: true
              }
            },
            data: this.chartData.regionData
          }
        ]
      }
      
      this.regionChart.setOption(option)
    },
    
    // 显示角色用户列表
    async showRoleUserList(roleName) {
      this.roleDialogTitle = `${roleName}用户列表`
      try {
        // 调用现有用户管理模块的查询接口
        const { data } = await getList({ pageNo: 1, pageSize: 100, role: roleName })
        this.roleUserList = data
        this.roleDialogVisible = true
      } catch (error) {
        console.error('获取用户列表失败:', error)
        this.$baseMessage('获取用户列表失败', 'error')
      }
    },
    
    // 处理窗口大小变化
    handleResize() {
      if (this.activeChart) {
        this.activeChart.resize()
      }
      if (this.roleChart) {
        this.roleChart.resize()
      }
      if (this.regionChart) {
        this.regionChart.resize()
      }
    }
  }
}
</script>

<style scoped>
.user-charts-container {
  width: 100%;
  padding: 16px;
  box-sizing: border-box;
}

.charts-wrapper {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: 20px;
  margin-top: 16px;
}

.chart-item {
  background-color: #fff;
  border-radius: 8px;
  padding: 16px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
}

.chart-title {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 12px;
  color: #333;
}

.chart-container {
  width: 100%;
  height: 300px;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .charts-wrapper {
    grid-template-columns: 1fr;
  }
  
  .chart-container {
    height: 250px;
  }
}
</style>