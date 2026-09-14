# 坐标系与字段说明

## 坐标系（重要）

不同接口要求不同坐标系，传错会导致位置偏差几百米。

| 坐标系 | 使用场景 |
| --- | --- |
| **WGS-84** | `/v1/stops/nearby`、`/v1/lines/realtime`、`/v1/lines/detail`（可选 lat/lng）、`/v1/reverse-geocode` 的入参；`stations[].lat/lng`、`wgsLat/wgsLng` 均为 WGS-84 |
| **GCJ-02** | `/v1/transit/plan` 的入参；`/v1/search` 返回的 `pois[].lat/lng` 为 GCJ-02 |

- 手机 GPS / 浏览器 Geolocation 给的是 **WGS-84**。
- 高德 / 腾讯地图使用的通常是 **GCJ-02**。
- 接口返回的每个坐标对象基本都带 `gpsType` 字段（`"wgs"` 或 `"gcj"`），可据此判断。

常见组合：

1. 用户当前位置（WGS）→ `/v1/stops/nearby` → 找线路和站点
2. 目的地名称 → `/v1/search` → 取 `pois[].lat/lng`（GCJ）→ `/v1/transit/plan`

## 常用字段

| 字段 | 含义 |
| --- | --- |
| `capacity` | 车厢拥挤度：`0` 宽松、`1` 适中、`2` 拥挤 |
| `arrivalTime` | 到站时间的毫秒级 Unix 时间戳；`-1` 表示未知 |
| `travelTime` | 距离目标站剩余秒数；`-1` 表示未知 |
| `eta` | `{ travelTime, arrivalTime, displayTime? }`；只有最近一辆驶向目标站的车辆有值 |
| `displayTime` | 上游给出的 `HH:MM` 预计到站展示时间 |
| `distance` / `distanceToDest` / `distanceToWaitStn` | 距离，单位米；部分场景缺失 |
| `status` | 线路状态文字：`等待发车`、`不在运营时间` 或空（正常运营） |
| `firstTime` / `lastTime` | 首班 / 末班时间（`HH:MM`，北京时间） |
| `preArrivalTime` | 无实时车辆但即将发车时的预计发车时间 |
| `lineType` | 换乘段类型：`0` 公交、`1` 地铁 |
| `isSubway` | 是否地铁线路 |
| `mode` | 时刻表模式：`scheduled` / `interval` / `special` / `unknown` |

## 各种 ID 的区别

| 名称 | 含义 | 用途 |
| --- | --- | --- |
| `cityId` | 城市 ID，如 `034` | 所有按城市查询的接口 |
| `lineId` | 线路（方向级）ID，如 `21283603183` | `/v1/lines/*` 系列 |
| `sId` | "线路 × 站点"的站点实例 ID，如 `021-15232` | `/v1/lines/realtime` 的 `station_id` |
| `physicalStId` | 物理站台 ID（一长串 hex） | `/v1/stops/detail` 的 `physical_st_id` |
| `namesakeStId` | 同名站点 ID | `/v1/stops/detail` 的可选参数 |
| `targetOrder` | 等待站点在线路上的序号 | `/v1/lines/realtime`、`/v1/lines/buses`、`/v1/lines/refresh` |
| `lineNo` | 上游内部编号，如 `r95817` | **一般不要用**；时刻表接口要的是乘客短名 `name`（如 `71`） |

拿到某个站点后，`/v1/stops/nearby` 与 `/v1/search` 会同时给出 `sId`、`physicalStId`、`namesakeStId`、`targetOrder` 和 `lineId`，可以直接串起后续请求。

## 已知行为与限制

1. **只有最近一辆车有 ETA**：上游只为最近一辆驶向目标站的车辆计算 `eta`，其余车辆仍会返回位置、速度、拥挤度，`eta` 为 `null`。
2. **地铁线路不支持 `/v1/lines/detail`**：会返回 `empty: true` 和 `hint`。地铁信息请用：
   - `/v1/stops/detail` 的 `metros`（只有线名，无时刻）
   - `/v1/stops/nearby` 的 `subwayLines[].directions`（含首末班）
   - `/v1/transit/plan`（换乘）
3. **时刻表多数为 `interval`**：上海多数线路是固定间隔发车，上游没有逐班数据，属正常。
4. **`/v1/lines/route` 可能少一个终点站标记**：`stopCount` 偶尔比 `/v1/lines/detail` 的 `stationsNum` 少 1，画线无碍；车站列表以 `/v1/lines/detail` 为准。
5. **数据仅覆盖中国大陆城市**：`/v1/my-location` 对境外 IP 会返回 `warning`。
6. **时间均为北京时间**，上游不提供其他时区。
