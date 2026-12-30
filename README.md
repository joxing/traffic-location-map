# 区域交通位置图制作系统 (Cloudflare Pages 部署包 v2)

## 更新内容
- 移除 `.ovmap` 加密文件导入，保留 XML / JSON 导入及奥维参数手动填写
- 新增实时重投影与跨坐标系纠偏引擎（`ReprojectTileLayer`）：
  - 完整支持奥维三种投影类型：**墨卡托全球 (WGS84)**、**墨卡托中国 (GCJ-02)**、**经纬度投影 (EPSG:4326)**
  - 支持经纬度投影地质图与墨卡托卫星/路网层无偏移叠加
- 优化「仅四角坐标标注」位置，紧贴角点内侧 3px 且不重叠
- 修复高清导出时矢量要素（范围框、多边形、路线、点、KML）与多层透明度的完整合成

## 部署方式
1. 推送本目录至 GitHub，在 Cloudflare Pages 连接仓库，构建输出目录填 `public`（会自动启用 `functions/api/tile.js` 同源代理）。
2. 或本地运行：
```bash
npm install -g wrangler
wrangler login
wrangler pages deploy public --project-name=traffic-location-map
```
