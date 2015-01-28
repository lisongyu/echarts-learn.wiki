#echarts  学习之路
=================================

###学习思路
---
1. [初识echarts](#初识echarts)
2. [编写自己的echarts图表](#编写自己的echarts图表)
3. [根据需求编写echarts图表](#根据需求编写echarts图表)

---
####初识echarts

####[echarts官方文档](http://echarts.baidu.com/)

1. [实例](http://echarts.baidu.com/doc/example.html)
	1.	[入门教程](http://echarts.baidu.com/doc/start.html)
	2.	主要实例分析（折线为主，柱状次之，其他辅助）
	3.	[主题学习](http://echarts.baidu.com/doc/example/themeDesigner.html)
	
2. [文档](http://echarts.baidu.com/doc/doc.html)
	1. 简介
	2. 名词解释
	3. 图表类型
	4. 引入ECharts
	5. 自定义构建echarts单文件
	6. 初始化
	7. 实例方法
	8. 选项
	9. 图数据表示
	10. 多级控制设计
	
3. 知识点总结
######添加多条 图例多条数据
``` javascript
/**
* 添加多个图例，多条数据便可实现
*/
 legend: {
   data:['进口量','出口量']//多条数据
         }
  {
   "name":"进口量",
   "type":"bar",
   "data":[5, 20, 40, 10, 10, 20]//X轴对应的数值
    },
    {
   "name":"出口量",
    "type":"bar",
   "data":[50, 120, 10, 70, 40, 62]
                        }
```
参考页面morelegend.html
######添加平均值，最大值最小值

``` javascript
/**
* 添加平均值，最大值最小值
*/
//最大值与最小值
  markPoint : {
  data : [
     {type : 'max', name: '最大值'},
     {type : 'min', name: '最小值'}
         ]
      },
//平均值
     markLine : {
     data : [
     {type : 'average', name: '平均值'}
            ]
     }
```
参考页面average.html

######折线与柱状图混合

``` javascript
/**
* 折线与柱状图混合
*/
 yAxis : [
 {
type : 'value'
  },
   //第二个纵轴坐标
   {
    type : 'value',
    name:'%'
   }
   ],
   //设置数据
   series : [
   {
  "name":"今年国内生产总值",
  "type":"bar",
  "data":[5, 20, 40, 10, 10, 20]//X轴对应的数值
},
   {
   "name":"去年比例",
   "type":"line",
    //结合
    yAxisIndex: 1,//Y轴第二坐标的索引
    "data":[50, 80, 10, 70, 40, 62]//X轴对应的数值
    }
	    ]
```
参考页面linebar.html

######响应式
``` javascript
/**
* 需结合jquery
*/
$(window).resize(function () {
 myChart.resize(option);
  });
```


---
####编写自己的echarts图表
要制作属于自己的图表首先一点就要应用到Ajax技术，因为每个图表中都有数据，而利用Ajax可以将数据与表现想分离，使工作进行模块化，便于协作开发。

根据option可知有三项数据可变分别如下
```javascript
 legend: { data:['销量']},
  xAxis : [{type : 'category',//种类
  data : ["衬衫","羊毛衫","雪纺衫","裤子","高跟鞋","袜子"]],
  series : [{
         "name":"销量",
          "type":"bar",
          "data":[5, 20, 40, 10, 10, 20]
          }]
```