# 全球地震数据热力图 WebGIS

基于 **Leaflet 1.9.4 + leaflet.heat 0.2.0** 的交互式全球地震热力图，使用 USGS 全球 M5.0+ 地震目录，并加入：

- 按震级加权的全球地震热力层；
- 可点击地震点属性面板（20+ 字段、周边地震、区域风光、震中卫星影像）；
- 中国省级行政区匹配与省份筛选；
- 2023—2026 年按月的累计时间轴；
- 高德 / Esri 底图、PB2002 板块边界、移动端响应式布局；
- 单文件 HTML，数据与照片均内联。

## 在线访问

**https://Guochenbing421.github.io/earthquake-heatmap-webgis/**

## 数据来源

- USGS FDSN Event Web Service
- PB2002 plate model（Bird, 2003）
- 阿里云 DataV 中国省级行政区边界
- Pixabay 区域风光照片
- Esri World Imagery / 高德地图

## 说明

本页面为地理信息系统课程项目演示。区域风光照片为区域地貌示意；底图与震中卫星影像需要联网。
