<!-- components/u-charts-line/u-charts-line.vue -->
<template>
  <view class="u-charts-line" :style="{ width: containerWidth, height: containerHeight }">
    <canvas class="chart-canvas" :id="finalCanvasId" :canvas-id="finalCanvasId" @touchstart="handleTouchStart"
      @touchend="handleTouchEnd"></canvas>
    <!-- Tooltip -->
    <view v-if="showTooltip && tooltipData" class="tooltip" :style="tooltipStyle">
      <view class="tooltip-title">{{ tooltipData.name }}</view>
      <view class="tooltip-content">
        <view class="tooltip-item" v-for="item in tooltipData.items" :key="item.seriesName">
          <view class="tooltip-marker" :style="{ backgroundColor: item.color }"></view>
          <text class="tooltip-text">{{ item.seriesName }}: {{ item.value }}</text>
        </view>
      </view>
    </view>
  </view>
</template>

<script>
import chartHelper from '../../libs/util/chartHelper.js';

export default {
  name: 'u-charts-line',
  props: {
    // ECharts 风格的配置项
    option: {
      type: Object,
      default: () => ({})
    },
    // 容器高度
    height: {
      type: [String, Number],
      default: 400
    },
    // 容器宽度
    width: {
      type: [String, Number],
      default: '100%'
    },
    // Canvas ID（可选，如果不传入则自动生成）
    canvasId: {
      type: String,
      default: ''
    }
  },
  data() {
    return {
      ctx: null,
      canvasWidth: 0,
      canvasHeight: 0,
      grid: { top: 10, right: 20, bottom: 25, left: 50 },
      // 存储系列数据用于事件处理
      seriesData: [],
      // 触摸相关信息
      touchInfo: {
        startX: 0,
        startY: 0
      },
      // Tooltip 相关
      showTooltip: false,
      tooltipData: null,
      tooltipStyle: {},
      // Canvas 位置信息
      canvasPosition: {
        left: 0,
        top: 0
      },
      // 防抖/节流相关
      lastTooltipX: null,
      lastDrawTime: 0,
      drawThrottleTimer: null,
      pendingTooltipX: null,
      // Tooltip 防抖时间（ms），增大此值可减少卡顿，但会降低响应速度
      tooltipThrottleDelay: 400
    };
  },
  computed: {
    containerHeight() {
      return typeof this.height === 'number' ? this.height + 'px' : this.height;
    },
    containerWidth() {
      return typeof this.width === 'number' ? this.width + 'px' : this.width;
    },
    // 计算最终的 canvasId：如果传入了 prop 则使用，否则自动生成
    finalCanvasId() {
      return this.canvasId || ('line-chart-' + Date.now());
    }
  },
  watch: {
    option: {
      handler(newOption) {
        this.drawChart(newOption);
      },
      deep: true
    }
  },
  mounted() {
    this.$nextTick(() => {
      this.initCanvas();
    });
  },
  beforeDestroy() {
    // 清理定时器，避免内存泄漏
    if (this.drawThrottleTimer) {
      clearTimeout(this.drawThrottleTimer);
      this.drawThrottleTimer = null;
    }
  },
  methods: {
    initCanvas() {
      try {
        const query = uni.createSelectorQuery().in(this);
        query.select('#' + this.finalCanvasId).boundingClientRect((res) => {
          if (res) {
            this.canvasWidth = res.width;
            this.canvasHeight = res.height;
            // 保存 canvas 位置信息
            this.canvasPosition.left = res.left || 0;
            this.canvasPosition.top = res.top || 0;

            // 创建canvas上下文
            this.ctx = uni.createCanvasContext(this.finalCanvasId, this);
            if (!this.ctx) {
              console.error('无法获取canvas绘图上下文');
              return;
            }

            this.drawChart(this.option);
          } else {
            console.error('无法获取canvas信息');
          }
        }).exec();
      } catch (error) {
        console.error('初始化canvas失败:', error);
      }
    },

    // 获取相对于 canvas 的坐标
    getCanvasPoint(e) {
      const touch = e.touches ? e.touches[0] : (e.changedTouches ? e.changedTouches[0] : null);
      if (!touch) return { x: 0, y: 0 };

      // 优先使用 x/y（相对于组件的坐标）
      // 如果没有，则使用 clientX/clientY 减去 canvas 位置
      let x = touch.x;
      let y = touch.y;

      if (x === undefined || y === undefined) {
        x = (touch.clientX || 0) - this.canvasPosition.left;
        y = (touch.clientY || 0) - this.canvasPosition.top;
      }

      return { x, y };
    },

    drawChart(option, shouldDraw = true) {
      if (!this.ctx || !option) return;

      try {
        // 从 option.grid 读取配置并更新 this.grid
        if (option.grid && option.grid !== false) {
          // 合并用户配置和默认配置
          this.grid = {
            top: option.grid.top !== undefined ? option.grid.top : this.grid.top,
            right: option.grid.right !== undefined ? option.grid.right : this.grid.right,
            bottom: option.grid.bottom !== undefined ? option.grid.bottom : this.grid.bottom,
            left: option.grid.left !== undefined ? option.grid.left : this.grid.left
          };
        }

        // 清空画布
        this.ctx.clearRect(0, 0, this.canvasWidth, this.canvasHeight);

        // 设置背景色
        if (option.backgroundColor) {
          this.ctx.setFillStyle(option.backgroundColor);
          this.ctx.fillRect(0, 0, this.canvasWidth, this.canvasHeight);
        }

        // 绘制标题
        let titleHeight = 0;
        if (option.title && option.title.text) {
          titleHeight = chartHelper.drawTitle(this.ctx, option.title, this.canvasWidth);
        }

        // 如果有标题，调整网格顶部边距
        if (titleHeight > 0) {
          this.grid.top = Math.max(this.grid.top, titleHeight + 10);
        }

        // 提取系列数据
        const series = option.series || [];
        const xAxis = option.xAxis || {};
        const yAxis = option.yAxis || {};

        // 处理x轴数据
        const xAxisData = chartHelper.processXAxisData(xAxis, series);

        // 计算数据范围
        let { minY, maxY } = chartHelper.calculateDataRange(series);

        // 如果 yAxis 配置中设置了 max 或 min，则使用配置的值
        if (yAxis.max !== undefined && yAxis.max !== null) {
          maxY = yAxis.max;
        }
        if (yAxis.min !== undefined && yAxis.min !== null) {
          minY = yAxis.min;
        }

        // 获取X轴padding配置，默认为0
        const xAxisPadding = option.xAxisPadding || 0;

        // 绘制图例（在网格调整之前）
        let legendHeight = 0;
        if (option.legend && option.legend.data) {
          const legendOption = {
            ...option.legend,
          };
          legendHeight = chartHelper.drawLegend(
            this.ctx,
            legendOption,
            this.grid,
            this.canvasWidth,
            chartHelper.defaultColors,
            this.canvasHeight,
            titleHeight
          );
        }

        // 绘制网格
        const drawVerticalLines = false
        if (option.grid !== false) {
          // 传递 yAxis.max 和 yAxis.min 给 drawGrid，确保网格线和坐标轴使用相同的刻度
          const forcedMin = yAxis.min !== undefined && yAxis.min !== null ? yAxis.min : undefined;
          const forcedMax = yAxis.max !== undefined && yAxis.max !== null ? yAxis.max : undefined;
          chartHelper.drawGrid(this.ctx, this.grid, this.canvasWidth, this.canvasHeight, xAxisData.length, minY, maxY, drawVerticalLines, xAxisPadding, forcedMin, forcedMax);
        }

        // 绘制坐标轴
        chartHelper.drawAxis(this.ctx, this.grid, this.canvasWidth, this.canvasHeight, xAxisData, minY, maxY, xAxis, yAxis, 'line', xAxisPadding);

        // 绘制折线
        this.drawSeries(series, xAxisData, minY, maxY, chartHelper.adjustedYMin, chartHelper.adjustedYMax, xAxisPadding);

        // 绘制到画布（如果 shouldDraw 为 true）
        if (shouldDraw) {
          this.ctx.draw();
        }
      } catch (error) {
        console.error('绘制图表失败:', error);
      }
    },

    drawSeries(series, xAxisData, minY, maxY, adjustedYMin, adjustedYMax, xAxisPadding = 0) {
      if (!series || series.length === 0) return;

      const chartWidth = this.canvasWidth - this.grid.left - this.grid.right;

      // 应用X轴padding
      const paddedChartWidth = chartWidth - 2 * xAxisPadding;

      const chartHeight = this.canvasHeight - this.grid.top - this.grid.bottom;

      this.seriesData = []; // 重置系列数据

      // 使用调整后的Y轴范围
      const useAdjustedY = adjustedYMin !== undefined && adjustedYMax !== undefined;
      const actualMinY = useAdjustedY ? adjustedYMin : minY;
      const actualMaxY = useAdjustedY ? adjustedYMax : maxY;

      // 首先绘制所有系列的填充区域（如果需要）
      series.forEach((serie, index) => {
        if (serie.type !== 'line') return;

        const color = serie.color || serie.itemStyle?.color || chartHelper.getColor(index);
        const fillArea = serie?.areaStyle || serie.fillArea;
        const smooth = serie.smooth === true;

        // 转换数据点为坐标
        const points = [];
        if (serie.data && Array.isArray(serie.data)) {
          serie.data.forEach((value, i) => {
            const actualValue = typeof value === 'object' && value !== null ? value.value : value;
            // 确保不会除以零，并应用X轴padding
            const x = this.grid.left + xAxisPadding + (xAxisData.length > 1 ? (i / (xAxisData.length - 1)) * paddedChartWidth : 0);
            // 使用调整后的Y轴范围计算Y坐标
            const y = this.grid.top + chartHeight - ((actualValue - actualMinY) / (actualMaxY - actualMinY || 1)) * chartHeight;
            points.push({
              x,
              y,
              value: actualValue,
              name: xAxisData[i] || i,
              seriesName: serie.name || `Series ${index}`
            });
          });
        }

        // 绘制填充区域
        if (fillArea && points.length > 0) {
          this.drawFillArea(points, color, smooth, this.grid.top + chartHeight);
        }
      });

      // 然后绘制所有系列的线条和点
      series.forEach((serie, index) => {
        if (serie.type !== 'line') return;

        const color = serie.color || serie.itemStyle?.color || chartHelper.getColor(index);
        const showSymbol = serie.showSymbol !== false;
        const smooth = serie.smooth === true;
        const lineWidth = serie.lineStyle?.width || 2;
        // 获取标签配置
        const label = serie.label || {};
        const showLabel = label.show === true;
        const labelColor = label.color || '#666';
        const labelPosition = label.position || 'top';

        // 转换数据点为坐标
        const points = [];
        if (serie.data && Array.isArray(serie.data)) {
          serie.data.forEach((value, i) => {
            const actualValue = typeof value === 'object' && value !== null ? value.value : value;
            // 确保不会除以零，并应用X轴padding
            const x = this.grid.left + xAxisPadding + (xAxisData.length > 1 ? (i / (xAxisData.length - 1)) * paddedChartWidth : 0);
            // 使用调整后的Y轴范围计算Y坐标
            const y = this.grid.top + chartHeight - ((actualValue - actualMinY) / (actualMaxY - actualMinY || 1)) * chartHeight;
            points.push({
              x,
              y,
              value: actualValue,
              name: xAxisData[i] || i,
              seriesName: serie.name || `Series ${index}`
            });
          });
        }

        // 保存系列数据用于事件处理
        this.seriesData.push({
          name: serie.name || `Series ${index}`,
          points,
          color
        });

        // 绘制线条
        if (points.length > 0) {
          this.ctx.setLineWidth(lineWidth);
          this.ctx.setStrokeStyle(color);
          this.ctx.setLineJoin('round');
          this.ctx.setLineCap('round');

          if (smooth && points.length > 1) {
            // 绘制平滑曲线
            this.drawSmoothLine(points);
          } else {
            // 绘制直线
            this.drawStraightLine(points);
          }

          this.ctx.stroke();

          // 绘制数据点
          if (showSymbol) {
            this.ctx.setFillStyle(color);
            points.forEach(point => {
              this.ctx.beginPath();
              this.ctx.arc(point.x, point.y, 4, 0, 2 * Math.PI);
              this.ctx.fill();

              this.ctx.beginPath();
              this.ctx.setFillStyle('#ffffff');
              this.ctx.arc(point.x, point.y, 2, 0, 2 * Math.PI);
              this.ctx.fill();

              this.ctx.setFillStyle(color);
            });
          }

          // 绘制标签
          if (showLabel) {
            this.drawLabels(points, labelColor, labelPosition);
          }
        }
      });
    },

    drawFillArea(points, color, smooth, chartBottom) {
      if (!points || points.length === 0) return;

      this.ctx.beginPath();

      // 移动到起始点
      this.ctx.moveTo(points[0].x, chartBottom);
      this.ctx.lineTo(points[0].x, points[0].y);

      if (smooth && points.length > 1) {
        // 平滑填充区域
        for (let i = 0; i < points.length - 1; i++) {
          const p0 = i === 0 ? points[0] : points[i - 1];
          const p1 = points[i];
          const p2 = points[i + 1];
          const p3 = i === points.length - 2 ? points[i + 1] : points[i + 2];

          // 计算控制点
          const cp1x = p1.x + (p2.x - p0.x) / 6;
          const cp1y = p1.y + (p2.y - p0.y) / 6;
          const cp2x = p2.x - (p3.x - p1.x) / 6;
          const cp2y = p2.y - (p3.y - p1.y) / 6;

          this.ctx.bezierCurveTo(cp1x, cp1y, cp2x, cp2y, p2.x, p2.y);
        }
      } else {
        // 直线填充区域
        for (let i = 1; i < points.length; i++) {
          this.ctx.lineTo(points[i].x, points[i].y);
        }
      }

      // 闭合路径到结束点
      this.ctx.lineTo(points[points.length - 1].x, chartBottom);
      this.ctx.closePath();

      // 设置填充样式
      if (typeof color === 'string' && color.startsWith('#')) {
        // 如果是十六进制颜色，转换为带透明度的颜色
        const hex = color.replace('#', '');
        const r = parseInt(hex.substring(0, 2), 16);
        const g = parseInt(hex.substring(2, 4), 16);
        const b = parseInt(hex.substring(4, 6), 16);
        this.ctx.setFillStyle(`rgba(${r}, ${g}, ${b}, 0.3)`);
      } else if (typeof color === 'string' && color.startsWith('rgb')) {
        // 如果是rgb颜色，转换为rgba颜色
        const rgb = color.replace('rgb(', '').replace(')', '');
        this.ctx.setFillStyle(`rgba(${rgb}, 0.3)`);
      } else {
        // 其他情况使用默认透明度
        this.ctx.setFillStyle('rgba(84, 112, 198, 0.3)');
      }

      this.ctx.fill();
    },

    drawStraightLine(points) {
      if (!points || points.length === 0) return;

      this.ctx.beginPath();
      points.forEach((point, i) => {
        if (i === 0) {
          this.ctx.moveTo(point.x, point.y);
        } else {
          this.ctx.lineTo(point.x, point.y);
        }
      });
    },

    drawSmoothLine(points) {
      if (!points || points.length < 2) return;

      this.ctx.beginPath();
      this.ctx.moveTo(points[0].x, points[0].y);

      // 对于只有两个点的情况，使用简单的二次贝塞尔曲线
      if (points.length === 2) {
        const controlX = (points[0].x + points[1].x) / 2;
        const controlY = (points[0].y + points[1].y) / 2;
        this.ctx.quadraticCurveTo(controlX, controlY, points[1].x, points[1].y);
        return;
      }

      // 对于多个点的情况，使用 Catmull-Rom 样条转贝塞尔曲线的方法
      // 这样可以确保所有点都在曲线上
      for (let i = 0; i < points.length - 1; i++) {
        const p0 = i === 0 ? points[0] : points[i - 1];
        const p1 = points[i];
        const p2 = points[i + 1];
        const p3 = i === points.length - 2 ? points[i + 1] : points[i + 2];

        // 计算控制点 (使用 Catmull-Rom 转贝塞尔)
        const cp1x = p1.x + (p2.x - p0.x) / 6;
        const cp1y = p1.y + (p2.y - p0.y) / 6;
        const cp2x = p2.x - (p3.x - p1.x) / 6;
        const cp2y = p2.y - (p3.y - p1.y) / 6;

        this.ctx.bezierCurveTo(cp1x, cp1y, cp2x, cp2y, p2.x, p2.y);
      }
    },

    // 绘制标签
    drawLabels(points, color, position) {
      if (!points || points.length === 0) return;

      points.forEach(point => {
        const label = point.value.toString();
        this.ctx.setFontSize(10);
        this.ctx.setFillStyle(color);
        this.ctx.setTextAlign('center');
        this.ctx.setTextBaseline('bottom');

        let x = point.x;
        let y = point.y;

        // 根据位置调整标签坐标
        switch (position) {
          case 'top':
            y -= 6;
            break;
          case 'bottom':
            y += 6;
            this.ctx.setTextBaseline('top');
            break;
          case 'left':
            x -= 6;
            this.ctx.setTextAlign('right');
            this.ctx.setTextBaseline('middle');
            break;
          case 'right':
            x += 6;
            this.ctx.setTextAlign('left');
            this.ctx.setTextBaseline('middle');
            break;
          default:
            y -= 10;
        }

        this.ctx.fillText(label, x, y);
      });
    },

    // 触摸事件处理
    handleTouchStart(e) {
      // 更新 canvas 位置（可能在滚动后改变）
      this.updateCanvasPosition();

      const point = this.getCanvasPoint(e);
      this.touchInfo.startX = point.x;
      this.touchInfo.startY = point.y;

      // 手指刚落下时也显示 tooltip
      this.showTooltipAtPosition(point.x, point.y);
    },

    handleTouchEnd(e) {
      // 更新 canvas 位置
      this.updateCanvasPosition();

      const point = this.getCanvasPoint(e);
      const endX = point.x;
      const endY = point.y;

      // 判断是否为点击事件
      const deltaX = Math.abs(endX - this.touchInfo.startX);
      const deltaY = Math.abs(endY - this.touchInfo.startY);

      if (deltaX < 5 && deltaY < 5) {
        this.handleChartClick(endX, endY);
      }

      // 隐藏 tooltip
      this.hideTooltip();
    },

    // 更新 canvas 位置信息
    updateCanvasPosition() {
      try {
        const query = uni.createSelectorQuery().in(this);
        query.select('#' + this.finalCanvasId).boundingClientRect((res) => {
          if (res) {
            this.canvasPosition.left = res.left || 0;
            this.canvasPosition.top = res.top || 0;
          }
        }).exec();
      } catch (error) {
        // 静默失败
      }
    },

    handleChartClick(x, y) {
      // 查找最近的数据点
      let minDistance = Infinity;
      let closestPoint = null;

      if (this.seriesData && this.seriesData.length > 0) {
        this.seriesData.forEach(series => {
          if (series.points && series.points.length > 0) {
            series.points.forEach(point => {
              const distance = Math.sqrt(Math.pow(point.x - x, 2) + Math.pow(point.y - y, 2));
              if (distance < minDistance && distance < 20) { // 20px 的点击范围
                minDistance = distance;
                closestPoint = {
                  seriesName: series.name,
                  name: point.name,
                  value: point.value,
                  color: series.color,
                  x: point.x,
                  y: point.y
                };
              }
            });
          }
        });
      }

      if (closestPoint) {
        // 触发点击事件
        this.$emit('click', {
          componentType: 'series',
          seriesType: 'line',
          seriesName: closestPoint.seriesName,
          name: closestPoint.name,
          value: closestPoint.value,
          color: closestPoint.color,
          event: {
            offsetX: closestPoint.x,
            offsetY: closestPoint.y
          }
        });
      }
    },

    // 提供类似 ECharts 的 setOption 方法
    setOption(option, notMerge = false) {
      if (notMerge) {
        this.drawChart(option);
      } else {
        // 简单合并配置
        try {
          const newOption = JSON.parse(JSON.stringify(this.option));
          Object.assign(newOption, option);
          this.drawChart(newOption);
        } catch (error) {
          console.error('合并配置失败:', error);
          this.drawChart(option);
        }
      }
    },

    // 提供类似 ECharts 的 resize 方法
    resize() {
      this.initCanvas();
    },

    // 节流函数：限制函数执行频率
    throttle(func, delay) {
      let lastCall = 0;
      return function (...args) {
        const now = Date.now();
        if (now - lastCall >= delay) {
          lastCall = now;
          func.apply(this, args);
        }
      };
    },

    // 显示 tooltip（带节流优化）
    showTooltipAtPosition(x, y) {
      const tooltipOption = this.option.tooltip;
      if (!tooltipOption || tooltipOption.show === false) {
        return;
      }

      // 查找最近的数据点
      let minDistance = Infinity;
      let closestPoints = [];

      if (this.seriesData && this.seriesData.length > 0) {
        // 找到所有系列中最近的数据点
        this.seriesData.forEach(series => {
          if (series.points && series.points.length > 0) {
            let closestPoint = null;
            let closestDist = Infinity;

            series.points.forEach(point => {
              const distance = Math.abs(point.x - x);
              if (distance < closestDist) {
                closestDist = distance;
                closestPoint = point;
              }
            });

            // 如果找到的点在合理范围内（50px），添加到结果中
            if (closestPoint && closestDist < 50) {
              closestPoints.push({
                seriesName: series.name,
                value: closestPoint.value,
                color: series.color,
                x: closestPoint.x,
                y: closestPoint.y
              });

              if (closestDist < minDistance) {
                minDistance = closestDist;
              }
            }
          }
        });
      }

      if (closestPoints.length > 0) {
        // 使用第一个点的 x 坐标和 name
        const firstPoint = closestPoints[0];
        const tooltipX = firstPoint.x;

        // 检查数据点是否发生变化（避免重复绘制相同位置）
        if (this.lastTooltipX !== null && Math.abs(this.lastTooltipX - tooltipX) < 1) {
          // 位置没有明显变化，只更新 tooltip 内容和位置，不重绘图表
          this.updateTooltipContent(closestPoints, firstPoint);
          return;
        }

        const xAxisData = this.option.xAxis?.data || [];
        const pointIndex = this.seriesData[0]?.points?.findIndex(p =>
          Math.abs(p.x - firstPoint.x) < 1
        ) || 0;
        const pointName = xAxisData[pointIndex] || firstPoint.name || '';

        // 检查是否有自定义 formatter
        const formatter = tooltipOption.formatter;
        
        if (formatter && typeof formatter === 'function') {
          // 使用自定义 formatter
          // 构建类似 ECharts 的参数格式
          const params = closestPoints.map((item, idx) => ({
            componentType: 'series',
            seriesType: 'line',
            seriesName: item.seriesName,
            seriesIndex: idx,
            name: pointName,
            dataIndex: pointIndex,
            value: item.value,
            color: item.color
          }));

          // 调用 formatter（支持单个参数或数组参数）
          const formatterResult = formatter(params.length === 1 ? params[0] : params);
          
          if (typeof formatterResult === 'string') {
            // 如果返回字符串，解析 HTML 格式的字符串
            // 格式：第一行是标题，后续行是内容项
            const lines = formatterResult.split('<br/>');
            const title = lines[0] || pointName;
            const items = lines.slice(1).map(line => {
              // 解析格式：系列名: 值
              const match = line.match(/^(.+?):\s*(.+)$/);
              if (match) {
                return {
                  seriesName: match[1].trim(),
                  value: match[2].trim(),
                  color: closestPoints[0]?.color || '#5470c6'
                };
              }
              return {
                seriesName: line.trim(),
                value: '',
                color: closestPoints[0]?.color || '#5470c6'
              };
            });
            
            this.tooltipData = {
              name: title,
              items: items.length > 0 ? items : closestPoints.map(item => ({
                ...item,
                value: String(item.value)
              }))
            };
          } else {
            // 如果返回对象或其他格式，使用默认逻辑
            const formatValue = (value) => {
              if (typeof value === 'number') {
                if (Number.isInteger(value)) {
                  return value.toString();
                }
                return value.toFixed(2);
              }
              return String(value);
            };

            this.tooltipData = {
              name: pointName,
              items: closestPoints.map(item => ({
                ...item,
                value: formatValue(item.value)
              }))
            };
          }
        } else {
          // 使用默认格式化逻辑
          const formatValue = (value) => {
            if (typeof value === 'number') {
              // 如果是整数，直接返回
              if (Number.isInteger(value)) {
                return value.toString();
              }
              // 如果是小数，保留2位小数
              return value.toFixed(2);
            }
            return String(value);
          };

          this.tooltipData = {
            name: pointName,
            items: closestPoints.map(item => ({
              ...item,
              value: formatValue(item.value)
            }))
          };
        }

        // 计算 tooltip 位置（使用相对于容器的坐标）
        const tooltipY = firstPoint.y;

        // 确保 tooltip 不超出画布边界
        // 注意：tooltip 宽度和高度需要使用 rpx，但这里我们先用 px 计算，然后转换
        const tooltipWidthPx = 150; // 估算 tooltip 宽度（px）
        const tooltipHeightPx = 80 + closestPoints.length * 20; // 估算 tooltip 高度（px）

        let leftPx = tooltipX + 10;
        let topPx = tooltipY - tooltipHeightPx / 2;

        // 如果超出右边界，显示在左侧
        if (leftPx + tooltipWidthPx > this.canvasWidth) {
          leftPx = tooltipX - tooltipWidthPx - 10;
        }

        // 如果超出左边界，调整到右侧
        if (leftPx < 0) {
          leftPx = tooltipX + 10;
        }

        // 如果超出上边界，调整到下方
        if (topPx < 0) {
          topPx = tooltipY + 10;
        }

        // 如果超出下边界，调整到上方
        if (topPx + tooltipHeightPx > this.canvasHeight) {
          topPx = tooltipY - tooltipHeightPx - 10;
        }

        // 确保位置在有效范围内
        leftPx = Math.max(0, Math.min(leftPx, this.canvasWidth - tooltipWidthPx));
        topPx = Math.max(0, Math.min(topPx, this.canvasHeight - tooltipHeightPx));

        this.tooltipStyle = {
          left: leftPx + 'px',
          top: topPx + 'px'
        };

        this.showTooltip = true;

        // 保存当前 tooltipX
        this.lastTooltipX = tooltipX;
        this.pendingTooltipX = tooltipX;

        // 使用节流限制重绘频率（每 tooltipThrottleDelay ms 最多重绘一次）
        this.throttledDrawChartWithTooltip();
      }
    },

    // 更新 tooltip 内容（不重绘图表）
    updateTooltipContent(closestPoints, firstPoint) {
      const tooltipOption = this.option.tooltip;
      const xAxisData = this.option.xAxis?.data || [];
      const pointIndex = this.seriesData[0]?.points?.findIndex(p =>
        Math.abs(p.x - firstPoint.x) < 1
      ) || 0;
      const pointName = xAxisData[pointIndex] || firstPoint.name || '';

      // 检查是否有自定义 formatter
      const formatter = tooltipOption?.formatter;
      
      if (formatter && typeof formatter === 'function') {
        // 使用自定义 formatter
        const params = closestPoints.map((item, idx) => ({
          componentType: 'series',
          seriesType: 'line',
          seriesName: item.seriesName,
          seriesIndex: idx,
          name: pointName,
          dataIndex: pointIndex,
          value: item.value,
          color: item.color
        }));

        const formatterResult = formatter(params.length === 1 ? params[0] : params);
        
        if (typeof formatterResult === 'string') {
          const lines = formatterResult.split('<br/>');
          const title = lines[0] || pointName;
          const items = lines.slice(1).map(line => {
            const match = line.match(/^(.+?):\s*(.+)$/);
            if (match) {
              return {
                seriesName: match[1].trim(),
                value: match[2].trim(),
                color: closestPoints[0]?.color || '#5470c6'
              };
            }
            return {
              seriesName: line.trim(),
              value: '',
              color: closestPoints[0]?.color || '#5470c6'
            };
          });
          
          this.tooltipData = {
            name: title,
            items: items.length > 0 ? items : closestPoints.map(item => ({
              ...item,
              value: String(item.value)
            }))
          };
        } else {
          const formatValue = (value) => {
            if (typeof value === 'number') {
              if (Number.isInteger(value)) {
                return value.toString();
              }
              return value.toFixed(2);
            }
            return String(value);
          };

          this.tooltipData = {
            name: pointName,
            items: closestPoints.map(item => ({
              ...item,
              value: formatValue(item.value)
            }))
          };
        }
      } else {
        // 使用默认格式化逻辑
        const formatValue = (value) => {
          if (typeof value === 'number') {
            if (Number.isInteger(value)) {
              return value.toString();
            }
            return value.toFixed(2);
          }
          return String(value);
        };

        this.tooltipData = {
          name: pointName,
          items: closestPoints.map(item => ({
            ...item,
            value: formatValue(item.value)
          }))
        };
      }

      // 更新 tooltip 位置
      const tooltipX = firstPoint.x;
      const tooltipY = firstPoint.y;
      const tooltipWidthPx = 150;
      const tooltipHeightPx = 80 + closestPoints.length * 20;

      let leftPx = tooltipX + 10;
      let topPx = tooltipY - tooltipHeightPx / 2;

      if (leftPx + tooltipWidthPx > this.canvasWidth) {
        leftPx = tooltipX - tooltipWidthPx - 10;
      }
      if (leftPx < 0) {
        leftPx = tooltipX + 10;
      }
      if (topPx < 0) {
        topPx = tooltipY + 10;
      }
      if (topPx + tooltipHeightPx > this.canvasHeight) {
        topPx = tooltipY - tooltipHeightPx - 10;
      }

      leftPx = Math.max(0, Math.min(leftPx, this.canvasWidth - tooltipWidthPx));
      topPx = Math.max(0, Math.min(topPx, this.canvasHeight - tooltipHeightPx));

      this.tooltipStyle = {
        left: leftPx + 'px',
        top: topPx + 'px'
      };
    },

    // 节流后的图表重绘方法
    throttledDrawChartWithTooltip() {
      // 清除之前的定时器
      if (this.drawThrottleTimer) {
        clearTimeout(this.drawThrottleTimer);
      }

      const throttleDelay = this.tooltipThrottleDelay;

      // 如果距离上次绘制时间超过 throttleDelay，立即绘制
      const now = Date.now();
      if (now - this.lastDrawTime >= throttleDelay) {
        this.lastDrawTime = now;
        if (this.pendingTooltipX !== null) {
          this.drawChartWithTooltip(this.option, this.pendingTooltipX);
          this.pendingTooltipX = null;
        }
      } else {
        // 否则延迟绘制
        this.drawThrottleTimer = setTimeout(() => {
          this.lastDrawTime = Date.now();
          if (this.pendingTooltipX !== null) {
            this.drawChartWithTooltip(this.option, this.pendingTooltipX);
            this.pendingTooltipX = null;
          }
          this.drawThrottleTimer = null;
        }, throttleDelay - (now - this.lastDrawTime));
      }
    },

    // 隐藏 tooltip
    hideTooltip() {
      this.showTooltip = false;
      this.tooltipData = null;
      this.lastTooltipX = null;
      this.pendingTooltipX = null;

      // 清除节流定时器
      if (this.drawThrottleTimer) {
        clearTimeout(this.drawThrottleTimer);
        this.drawThrottleTimer = null;
      }

      // 重新绘制图表，移除 tooltip 指示线
      if (this.option) {
        this.drawChart(this.option);
      }
    },

    // 带 tooltip 指示线的图表绘制
    drawChartWithTooltip(option, tooltipX) {
      if (!this.ctx || !option || tooltipX === undefined) {
        console.warn('drawChartWithTooltip: 缺少必要的参数或上下文');
        return;
      }

      try {
        // 先绘制正常图表（不立即提交）
        this.drawChart(option, false);

        // 然后绘制 tooltip 指示线
        // 绘制垂直指示线
        this.ctx.setLineWidth(1);
        this.ctx.setStrokeStyle('#999');
        this.ctx.setLineDash([5, 5]);
        this.ctx.beginPath();
        this.ctx.moveTo(tooltipX, this.grid.top);
        this.ctx.lineTo(tooltipX, this.canvasHeight - this.grid.bottom);
        this.ctx.stroke();
        this.ctx.setLineDash([]);

        // 绘制数据点标记
        if (this.seriesData && this.seriesData.length > 0) {
          this.seriesData.forEach(series => {
            if (series.points && series.points.length > 0) {
              const point = series.points.find(p => Math.abs(p.x - tooltipX) < 1);
              if (point) {
                const color = series.color;
                // 绘制外圈
                this.ctx.setFillStyle(color);
                this.ctx.beginPath();
                this.ctx.arc(point.x, point.y, 6, 0, 2 * Math.PI);
                this.ctx.fill();

                // 绘制内圈（白色）
                this.ctx.setFillStyle('#ffffff');
                this.ctx.beginPath();
                this.ctx.arc(point.x, point.y, 3, 0, 2 * Math.PI);
                this.ctx.fill();
              }
            }
          });
        }

        // 最后统一提交绘制
        this.ctx.draw();
      } catch (error) {
        console.error('绘制带 tooltip 的图表失败:', error);
        // 如果出错，尝试重新绘制正常图表
        this.drawChart(option, true);
      }
    }
  }
};
</script>

<style scoped>
.u-charts-line {
  position: relative;
}

.chart-canvas {
  width: 100%;
  height: 100%;
  display: block;
}

.tooltip {
  position: absolute;
  background: rgba(50, 50, 50, 0.9);
  border-radius: 8rpx;
  padding: 16rpx 20rpx;
  color: #fff;
  font-size: 24rpx;
  z-index: 1000;
  pointer-events: none;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.3);
  min-width: 200rpx;
  max-width: 300rpx;
}

.tooltip-title {
  font-size: 26rpx;
  font-weight: 600;
  margin-bottom: 12rpx;
  padding-bottom: 8rpx;
  border-bottom: 1rpx solid rgba(255, 255, 255, 0.3);
}

.tooltip-content {
  display: flex;
  flex-direction: column;
  gap: 8rpx;
}

.tooltip-item {
  display: flex;
  align-items: center;
  gap: 12rpx;
}

.tooltip-marker {
  width: 16rpx;
  height: 16rpx;
  border-radius: 50%;
  flex-shrink: 0;
}

.tooltip-text {
  font-size: 24rpx;
  color: #fff;
  white-space: nowrap;
}
</style>