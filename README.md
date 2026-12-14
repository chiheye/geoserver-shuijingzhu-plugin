# geoserver-shuijingzhu-plugin
geoserver 3.0.2可将水经注万能地图下载器 导出的 `.dat` + `.idx` 离线瓦片包直接作为 **栅格数据存储（Raster Data Source）** 挂载到 GeoServer，并对外发布为标准 **WMS / WCS / WMTS（GeoWebCache）** 服务。
**部署到 GeoServer**
   将 `gs-shuijingzhu-store-1.0.0.jar` 复制到 GeoServer 的 `WEB-INF/lib/` 目录（例如 `webapps/geoserver/WEB-INF/lib/`），然后重启 GeoServer。
