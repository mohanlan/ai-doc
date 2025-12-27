# DC PDA API接口文档

> 完整的REST API接口说明与使用指南
>
> 版本: v1.4.7 | 最后更新: 2025-12-27

---

## 📋 目录

1. [API基础配置](#api基础配置)
2. [认证与授权](#认证与授权)
3. [API端点分类](#api端点分类)
4. [请求响应格式](#请求响应格式)
5. [错误处理](#错误处理)
6. [API详细说明](#api详细说明)

---

## API基础配置

### 主要文件位置

> **AI 导航**: 所有API逻辑集中在以下文件

| 类型 | 文件路径 | 说明 |
|------|---------|------|
| **接口定义** | `lib/api/Api.dart` | 50+ API方法，1815行代码，所有接口逻辑集中在此 |
| **网络配置** | `lib/api/ApiUtils.dart` | HTTP客户端封装、拦截器、Token管理 |
| **数据模型** | `lib/api/model/` | 90+ 数据模型，分为18个子文件夹 |
| **响应封装** | `lib/api/ApiResponse.dart` | 统一响应数据结构 |
| **JSON工具** | `lib/api/JsonParseUtil.dart` | JSON解析辅助工具 |

**重要**:
- 所有业务API调用都在 `Api.dart` 中定义
- 不是分散在各个业务模块的文件中
- 修改API逻辑时，直接定位到 `lib/api/Api.dart:1-1815`

### 服务器地址

```dart
// lib/api/ApiUtils.dart
baseUrl: 'http://192.168.60.80:80'
```

**其他可用环境** (已注释):
```dart
// 生产环境
// baseUrl: 'https://www.eastwinbip.com/api'

// 测试环境
// baseUrl: 'https://test.eastwinbip.com/api'

// 开发环境
// baseUrl: 'http://192.168.30.102:32384'
```

### 请求头配置

#### 基础请求头
```dart
{
  'Authorization': 'Basic c3dvcmQ6c3dvcmRfc2VjcmV0',
  'Blade-Requested-With': 'BladeHttpRequest',
  'Blade-Auth': 'bearer {access_token}',
  'Content-Type': 'application/json',
  'Tenant-Id': '000000',
  'X-Dev-ID': '{device_id}' // 可选,设备ID
}
```

#### 请求头说明

| Header | 必需 | 说明 |
|--------|------|------|
| Authorization | ✅ | Basic认证头,固定值 |
| Blade-Requested-With | ✅ | Blade框架标识 |
| Blade-Auth | ✅ | Bearer Token认证 |
| Content-Type | ✅ | 默认application/json |
| Tenant-Id | ✅ | 租户ID,固定'000000' |
| X-Dev-ID | ❌ | 设备ID,用于设备授权 |

---

## 认证与授权

### OAuth2 密码授权模式

#### 1. 密码加密

**端点**: `GET /blade-pda/common/encryption`

**请求参数**:
```
?text={plain_password}
```

**响应**:
```json
{
  "code": 200,
  "success": true,
  "data": "encrypted_password_string",
  "msg": "操作成功"
}
```

**调用示例**:
```dart
final encryptedPwd = await Api().encryptPassword(context, 'myPassword123');
```

---

#### 2. 用户登录

**端点**: `POST /blade-auth/oauth/token`

**Content-Type**: `application/x-www-form-urlencoded`

**特殊请求头**:
```dart
{
  'Authorization': 'Basic c3dvcmQ6c3dvcmRfc2VjcmV0',
  'Tenant-Id': '000000',
  'Blade-Requested-With': 'BladeHttpRequest'
}
```

**请求体** (FormData):
```dart
{
  'grant_type': 'password',
  'username': 'admin',
  'password': '{encrypted_password}',
  'scope': 'all',
  'tenantId': '000000'
}
```

**响应**:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsIn...",
  "token_type": "bearer",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsIn...",
  "expires_in": 3600,
  "scope": "all",
  "license": "powered by blade",
  "user_id": "1234567890",
  "user_name": "admin",
  "nick_name": "管理员",
  "dept_id": "100004",
  "tenant_id": "000000"
}
```

**调用示例**:
```dart
final user = await Api().login(context, 'admin', 'password123');
// Token自动保存到Hive
```

---

#### 3. 登录后初始化

**端点**: `GET /blade-pda/common/after-login`

**用途**: 获取用户组织、权限等信息

**响应**:
```json
{
  "code": 200,
  "success": true,
  "data": {
    "orgs": [
      {
        "id": "A5BE693A-933A-48EB-BDE3-7F54AF1C3130",
        "orgName": "深圳市联合东创科技有限公司(东莞总部）",
        "orgCode": "DC",
        "orgId": "100004"
      }
    ],
    "dcPdaAuthority": {
      "userId": "1234567890",
      "userName": "admin",
      "orgId": "100004",
      "permissions": ["pda:*"]
    }
  }
}
```

**数据缓存**:
```dart
Hive.box('dc-pda').put('orgs', data['orgs']);
Hive.box('dc-pda').put('authority', data['dcPdaAuthority']);
```

---

#### 4. Token刷新

**端点**: `POST /blade-auth/oauth/token`

**请求参数**:
```
?tenantId=000000
&refresh_token={refresh_token}
&grant_type=refresh_token
&scope=all
```

**响应**: 同登录响应

**自动刷新机制**:
```dart
// ApiUtils中的拦截器自动处理
if (response.statusCode == 401) {
  bool success = await refreshToken();
  if (success) {
    // 重试原请求
    return retry(originalRequest);
  }
}
```

---

## API端点分类

### 端点总览

| 分类 | 端点数 | 说明 |
|------|--------|------|
| [认证相关](#1-认证相关) | 4个 | 登录、刷新Token |
| [库存管理](#2-库存管理) | 5个 | 库存查询、库位 |
| [收货入库](#3-收货入库) | 10个 | 收货、入库 |
| [出库发货](#4-出库发货) | 8个 | 出库、发货 |
| [质量检验](#5-质量检验) | 8个 | IQC/OQC/IPQC质检 |
| [SIP质检](#6-sip质检) | 7个 | 品质巡检 |
| [装箱打包](#7-装箱打包) | 12个 | 装箱、绑定 |
| [生产管理](#8-生产管理) | 3个 | 生产报工 |
| [物料追溯](#9-物料追溯) | 2个 | 关键物料追踪 |
| [仓库盘点](#10-仓库盘点) | 4个 | 盘点作业 |
| [单据审批](#11-单据审批) | 2个 | 单据查询、提交 |
| [辅助功能](#12-辅助功能) | 8个 | 打印、文件上传 |

---

## 请求响应格式

### 统一响应结构

```typescript
interface ApiResponse<T> {
  code: number;           // 状态码: 200成功, 401未授权, 500服务器错误
  success: boolean;       // 是否成功
  data: T | null;         // 响应数据
  msg: string;            // 提示消息
}
```

### 分页响应结构

```typescript
interface DcPage<T> {
  records: T[];           // 数据列表
  total: number;          // 总记录数
  size: number;           // 每页大小
  current: number;        // 当前页码
  pages: number;          // 总页数
}
```

### 响应示例

#### 成功响应
```json
{
  "code": 200,
  "success": true,
  "data": {
    "id": "123",
    "name": "测试物料"
  },
  "msg": "查询成功"
}
```

#### 失败响应
```json
{
  "code": 500,
  "success": false,
  "data": null,
  "msg": "物料不存在"
}
```

#### 分页响应
```json
{
  "code": 200,
  "success": true,
  "data": {
    "records": [{...}, {...}],
    "total": 100,
    "size": 10,
    "current": 1,
    "pages": 10
  },
  "msg": "查询成功"
}
```

---

## 错误处理

### HTTP状态码

| 状态码 | 说明 | 处理方式 |
|--------|------|---------|
| 200 | 请求成功 | 正常处理数据 |
| 401 | 未授权/Token过期 | 自动刷新Token并重试 |
| 403 | 权限不足 | 提示用户无权限 |
| 404 | 资源不存在 | 提示找不到资源 |
| 500 | 服务器错误 | 显示错误消息 |

### 业务错误码

```dart
if (response.code == 200 && response.success) {
  // 成功
} else {
  // 失败,显示 response.msg
  DialogUtils.showError(response.msg);
}
```

### 拦截器

#### LogInterceptor
```dart
// 日志拦截器 - 记录所有请求
onRequest: (options, handler) {
  print('REQUEST[${options.method}] => PATH: ${options.path}');
}
onResponse: (response, handler) {
  print('RESPONSE[${response.statusCode}] => DATA: ${response.data}');
}
```

#### CurlLogInterceptor
```dart
// cURL命令日志 - 方便调试
onRequest: (options, handler) {
  print('curl --request ${options.method} \\');
  print('  --url ${options.baseUrl}${options.path}');
  print('  --header "Authorization: ${options.headers['Authorization']}"');
}
```

#### TokenInterceptor
```dart
// Token自动刷新拦截器
onError: (err, handler) {
  if (err.response?.statusCode == 401) {
    // Token过期,自动刷新
    await refreshToken();
    return retry(err.requestOptions);
  }
}
```

---

## API详细说明

### 1. 认证相关

#### 1.1 密码加密
```dart
Future<String> encryptPassword(BuildContext context, String password)
```
- **方法**: GET
- **路径**: `/blade-pda/common/encryption`
- **参数**: `text` - 明文密码
- **返回**: 加密后的密码字符串

---

#### 1.2 用户登录
```dart
Future<User?> login(BuildContext context, String username, String password)
```
- **方法**: POST (FormData)
- **路径**: `/blade-auth/oauth/token`
- **参数**: username, password(加密后), grant_type, scope, tenantId
- **返回**: User对象 (包含access_token, refresh_token等)

---

#### 1.3 登录后初始化
```dart
Future<void> afterLogin(BuildContext context)
```
- **方法**: GET
- **路径**: `/blade-pda/common/after-login`
- **返回**: 组织列表、权限信息

---

#### 1.4 版本检查
```dart
Future<Map<String, dynamic>> loadVersion(BuildContext context)
```
- **方法**: GET
- **路径**: `/blade-bip/test/pda/version/the-latest-version`
- **返回**: 最新版本信息

---

### 2. 库存管理

#### 2.1 库存查询
```dart
Future<Map<String, dynamic>> stockSearch(BuildContext context, Map<String, dynamic> params)
```
- **方法**: GET
- **路径**: `/blade-pda/common/search-stock`
- **参数**:
  - `materialCode` - 物料编码
  - `stockLocationCode` - 库位编码
  - `orgId` - 组织ID
- **返回**: 库存详情

---

#### 2.2 库存展示
```dart
Future<List<StockShow>> stockShowSearch(BuildContext context, Map<String, dynamic> params)
```
- **方法**: GET
- **路径**: `/blade-pda/stock/show`
- **返回**: 库存展示列表 (StockShow[])

---

#### 2.3 库位查询
```dart
Future<DcWmsWarehouseLocation> bipStockSearch(BuildContext context, Map<String, dynamic> params)
```
- **方法**: GET
- **路径**: `/blade-bip/dc-wms-warehouse-location/search-by-qrcode`
- **参数**: `qrcode` - 库位二维码
- **返回**: 库位信息 (DcWmsWarehouseLocation)

---

#### 2.4 库位映射
```dart
Future<Map> stockMap(BuildContext context, String orgId)
```
- **方法**: GET
- **路径**: `/blade-erp/feign/client/erp/stock-map`
- **参数**: `orgId` - 组织ID
- **返回**: 库位映射关系

---

#### 2.5 优先库位
```dart
Future<List<String>> getPriorityPositions(BuildContext context, String orgId)
```
- **方法**: GET
- **路径**: `/blade-system/dict-biz/dictionary?code=DC_PDA_R_TRANSFER_{orgId}`
- **返回**: 优先库位列表

---

### 3. 收货入库

#### 3.1 收货查询
```dart
Future<Delivery> deliverySearch(BuildContext context, Map<String, dynamic> params)
```
- **方法**: GET
- **路径**: `/blade-pda/receive/search`
- **参数**:
  - `qrcode` - 收货单二维码
  - `orgId` - 组织ID
- **返回**: Delivery对象

---

#### 3.2 单个收货项查询
```dart
Future<DeliveryItem> deliverySingleSearch(BuildContext context, Map<String, dynamic> params)
```
- **方法**: GET
- **路径**: `/blade-pda/receive/search-single`
- **返回**: DeliveryItem对象

---

#### 3.3 收货提交
```dart
Future<String?> deliverySubmit(BuildContext context, Map<String, dynamic> requestData)
```
- **方法**: POST
- **路径**: `/blade-pda/receive/submit`
- **请求体**:
```json
{
  "deliveryId": "123",
  "items": [
    {
      "itemId": "456",
      "receivedQty": 100,
      "stockLocationCode": "A-01-01"
    }
  ]
}
```
- **返回**: 成功消息

---

#### 3.4 入库物料查询
```dart
Future<List<StockInMaterial>?> searchStockIn(BuildContext context, String qrcode, String orgId)
```
- **方法**: GET
- **路径**: `/blade-pda/stock-in/search-material`
- **参数**: `qrcode`, `orgId`
- **返回**: 入库物料列表

---

#### 3.5 入库提交
```dart
Future<String> doSubmitStockIn(BuildContext context, InStockOrder inStockOrder)
```
- **方法**: POST
- **路径**: `/blade-pda/stock-in/submit`
- **请求体**: InStockOrder对象
- **返回**: 入库单号

---

#### 3.6 生产入库查询
```dart
Future<ProductionInItem> productionInSingleSearch(BuildContext context, Map<String, dynamic> params)
```
- **方法**: GET
- **路径**: `/blade-pda/production-in/search`
- **返回**: ProductionInItem对象

---

#### 3.7 生产入库提交
```dart
Future<String> productionInSubmit(BuildContext context, Map<String, dynamic> requestData)
```
- **方法**: POST
- **路径**: `/blade-pda/production-in/submit`
- **返回**: 入库单号

---

#### 3.8 线边仓入库明细
```dart
doSearchBipInStockDetail(BuildContext context, String qrcode)
```
- **方法**: GET
- **路径**: `/blade-bip/dc-wms-in-stock-detail/query-source-documents-by-type`
- **参数**: `type=DC_WMS_IN_TYPE_LEW`, `sourceId`
- **返回**: DcWmsInStockDetail[]

---

#### 3.9 线边仓入库提交
```dart
doSubmitBipInStock(BuildContext context, DcWmsInStock dcWmsInStock)
```
- **方法**: POST
- **路径**: `/blade-bip/dc-wms-in-stock/submit-audit`
- **返回**: 成功消息

---

#### 3.10 SN物料检查提交
```dart
Future<Map> sncheckSubmit(BuildContext context, Map<String, dynamic> requestData)
```
- **方法**: POST
- **路径**: `/blade-pda/sn-material-check/submit`
- **返回**: 检查结果

---

### 4. 出库发货

#### 4.1 出库单列表
```dart
Future<DcPage<DcWmsOutStock>?> doSearchBipOutOrder(BuildContext context, String? userId)
```
- **方法**: GET
- **路径**: `/blade-bip/dc-wms-out-stock/list-all`
- **参数**:
  - `size`: 10000
  - `current`: 1
  - `outStockType`: DC_WMS_OUT_TYPE_LINE_EDGE
  - `outStockStatus`: DC_WMS_OUT_STATUS_PM
  - `processingPersonnel`: userId
- **返回**: 分页的出库单列表

---

#### 4.2 出库单详情
```dart
Future<DcWmsOutStock> doSearchBipOutStockDetail(BuildContext context, String qrcode)
```
- **方法**: GET
- **路径**: `/blade-bip/dc-wms-out-stock/detail-by-code`
- **参数**: `code` - 出库单号
- **返回**: DcWmsOutStock对象

---

#### 4.3 出库提交
```dart
doSubmitBipOutStock(BuildContext context, DcWmsOutStock? dcWmsOutStock)
```
- **方法**: POST
- **路径**: `/blade-bip/dc-wms-out-stock/submit-audit`
- **请求体**: DcWmsOutStock对象
- **返回**: 成功消息

---

#### 4.4 出货单查询 (装箱模式)
```dart
Future<SoOutPlanPage> soOutPlanSearch(BuildContext context, Map<String, dynamic> params)
```
- **方法**: POST
- **路径**: `/blade-bip/SoOutPlan/getBipOutList`
- **请求体**:
```json
{
  "query": {
    "current": 1,
    "size": 1000
  },
  "billNo": "SO202501010001",
  "proName": "产品名称",
  "materialName": "物料名称"
}
```
- **返回**: SoOutPlanPage (分页数据)

---

#### 4.5 装箱完成检查
```dart
Future<ApiResponse<Map<String, dynamic>>> pdaEndBoxCheck(BuildContext context, String outId)
```
- **方法**: GET
- **路径**: `/blade-bip/SoOutPlan/endBoxCheck`
- **参数**: `outId` - 出货单ID
- **返回**: 检查结果 (是否可以完成装箱)

---

#### 4.6 二维码查询物料 (无清单模式)
```dart
Future<Map<String, dynamic>> pdaQrcodeSearchMaterial(BuildContext context, String qrcode)
```
- **方法**: GET
- **路径**: `/blade-pda/common/qrcode-search`
- **参数**: `qrcode` - 物料二维码
- **返回**: 物料信息

---

#### 4.7 通用数据搜索
```dart
Future<Map<String, dynamic>> searchData(BuildContext context, String type, String text)
```
- **方法**: GET
- **路径**: `/blade-pda/barcode/search-data`
- **参数**:
  - `type` - 查询类型
  - `text` - 查询内容
- **返回**: 查询结果

---

#### 4.8 条码查询 (ERP)
```dart
Future<Map<String, dynamic>> searchErpBarCode(BuildContext context, String qrcode)
```
- **方法**: GET
- **路径**: `/blade-erp/feign/client/erp/barcode/search`
- **参数**: `barcode` - 条码
- **返回**: 条码信息

---

### 5. 质量检验

#### 5.1 质检物料查询
```dart
Future<QcMaterial> searchQcMaterial(BuildContext context, String qrcode, String qcType)
```
- **方法**: GET
- **路径**: `/blade-bip/qc/load-material`
- **参数**:
  - `qrcode` - 物料二维码
  - `qcType` - 质检类型 (收料IQC/出货OQC/巡检IPQC)
- **返回**: QcMaterial对象

**QcMaterial结构**:
```dart
class QcMaterial {
  String? materialCode;      // 物料编码
  String? materialName;      // 物料名称
  String? batchNo;           // 批次号
  double? qty;               // 数量
  String? qcResult;          // 质检结果
  List<QcRule>? rules;       // 质检规则
}
```

---

#### 5.2 质检提交
```dart
Future<QcRequestBody> doSubmitQc(BuildContext context, QcRequestBody qcRequestBody)
```
- **方法**: POST
- **路径**: `/blade-bip/qc/submit`
- **请求体**:
```json
{
  "qcId": "123",
  "materialCode": "M001",
  "batchNo": "LOT20250101",
  "qcType": "收料IQC",
  "qcResult": "OK",
  "qcItems": [
    {
      "itemName": "外观检查",
      "result": "OK",
      "remark": ""
    }
  ],
  "operator": "张三",
  "operatorId": "001"
}
```
- **返回**: QcRequestBody (带ID)

---

#### 5.3 SN物料查询
```dart
Future<Map<String, dynamic>> searchSnMaterial(BuildContext context, String qrcode, String qrcodeType, String checkType)
```
- **方法**: GET
- **路径**: `/blade-pda/sn-material-check/search`
- **参数**: `qrcode`, `qrcodeType`, `checkType`
- **返回**: 物料信息

---

#### 5.4 SN记录查询
```dart
Future<Map<String, dynamic>> searchSnRecord(BuildContext context, String qrcode)
```
- **方法**: GET
- **路径**: `/blade-bip/SnRecord/{qrcode}`
- **返回**: SN记录

---

#### 5.5 操作员列表
```dart
Future<Map> operatorList(BuildContext context, String bizOrgId, String operatorType)
```
- **方法**: GET
- **路径**: `/blade-erp/erp/operator/list`
- **参数**:
  - `bizOrgId` - 组织ID
  - `operatorType` - 操作员类型
  - `size`: 10000
- **返回**: 操作员列表

---

#### 5.6 工序流程列表
```dart
Future<List<ForwardProcess>> forwardProcessList(BuildContext context, String? code)
```
- **方法**: GET
- **路径**: `/blade-bip/dc/mes/forward/get-reference-process`
- **参数**:
  - `code` - 工序编码 (可选)
  - `size`: 10000
- **返回**: ForwardProcess[]

---

#### 5.7 文件上传 (MinIO)
```dart
Future<String> uploadFileToMinio(File file, String bucketName)
```
- **方法**: POST (Multipart)
- **路径**: `/blade-resource/oss/endpoint/put-file-attach-by-bucket-name`
- **请求体**: FormData
  - `bucketName` - 存储桶名称
  - `fileName` - 文件名
  - `file` - 文件流
- **返回**: OSS文件链接 (可直接访问)

**使用示例**:
```dart
File photo = File('/path/to/photo.jpg');
String link = await Api().uploadFileToMinio(photo, 'qc-photos');
// link: "http://minio.example.com/qc-photos/photo_123.jpg"
```

---

#### 5.8 批量质检物料查询
(通过 `searchQcMaterial` 循环调用实现)

---

### 6. SIP质检

#### 6.1 按检验单号查询
```dart
Future<SipInspection?> searchSipByInspectionNo(BuildContext context, String inspectionNo)
```
- **方法**: GET
- **路径**: `/blade-pda/DcQcInspection/page` (分页查询后本地过滤)
- **参数**:
  - `current`: 1
  - `size`: 50
  - `inspectionNo` - 检验单号
- **返回**: SipInspection对象

---

#### 6.2 按来源单号查询
```dart
Future<SipInspection?> searchSipBySourceBill(BuildContext context, String billNo)
```
- **方法**: GET
- **路径**: `/blade-pda/DcQcInspection/page`
- **参数**:
  - `sourceNo` - 来源单号
- **返回**: SipInspection对象

---

#### 6.3 按标签类型查询列表
```dart
Future<List<SipInspectionListItem>> searchInspectionsByTabType(BuildContext context, String tabType)
```
- **方法**: GET
- **路径**: `/blade-pda/DcQcInspection/page`
- **参数**:
  - `tabType` - 标签类型:
    - `MINE` - 我的
    - `IN_PROGRESS` - 进行中
    - `COMPLETED` - 已完成
  - `current`: 1
  - `size`: 50
  - `inspectorId` - 检验员ID (MINE类型时必需)
- **返回**: SipInspectionListItem[]

---

#### 6.4 获取检验单详情
```dart
Future<SipInspection?> getSipInspectionDetail(BuildContext context, String inspectionId)
```
- **方法**: GET
- **路径**: `/blade-pda/DcQcInspection/{inspectionId}/detail`
- **返回**: SipInspection对象

**SipInspection结构**:
```dart
class SipInspection {
  SipInspectionHead? head;      // 头信息
  List<SipInspectionItem>? items; // 检验项列表
}

class SipInspectionHead {
  String? inspectionId;
  String? inspectionNo;          // 检验单号
  String? sourceNo;              // 来源单号
  String? materialCode;          // 物料编码
  String? materialName;          // 物料名称
  String? inspectType;           // 检验类型
  String? inspectStatus;         // 状态 (DRAFT/IN_PROGRESS/COMPLETED)
  String? inspectorName;         // 检验员
  String? lotNo;                 // 批次号
  String? remark;                // 备注
}

class SipInspectionItem {
  String? groupName;             // 分组名称
  String? categoryName;          // 类别名称
  String? itemName;              // 检验项名称
  String? valueType;             // 值类型:
                                 //   BOOL - 布尔值
                                 //   SINGLE_MEASURE - 单次测量
                                 //   MULTI_MEASURE - 多次测量
  double? minSpec;               // 最小规格
  double? maxSpec;               // 最大规格
  String? targetSpec;            // 目标值
  String? unit;                  // 单位
  String? groupImage;            // 分组图片SOP
  String? categoryImage;         // 类别图片SOP
  List<SipInspectionMeasure>? measures; // 多次测量数据
}

class SipInspectionMeasure {
  int? seqNo;                    // 序号
  double? value;                 // 测量值
}
```

---

#### 6.5 保存检验结果 (草稿)
```dart
Future<void> saveSipInspectionResult(BuildContext context, String inspectionId, Map<String, dynamic> requestData)
```
- **方法**: POST
- **路径**: `/blade-pda/DcQcInspection/{inspectionId}/save`
- **请求体**:
```json
{
  "items": [
    {
      "itemId": "123",
      "valueType": "BOOL",
      "boolValue": true
    },
    {
      "itemId": "456",
      "valueType": "SINGLE_MEASURE",
      "measureValue": 5.01
    },
    {
      "itemId": "789",
      "valueType": "MULTI_MEASURE",
      "measures": [
        {"seqNo": 1, "value": 10.02},
        {"seqNo": 2, "value": 10.03}
      ]
    }
  ]
}
```
- **返回**: 无 (success: true即可)

---

#### 6.6 提交检验
```dart
Future<void> submitSipInspection(BuildContext context, SipInspection data)
```
- **方法**: POST
- **路径**: `/blade-pda/DcQcInspection/{inspectionId}/submit`
- **请求体**:
```json
{
  "remark": "检验完成,所有项目合格",
  "force": false
}
```
- **返回**: 无 (success: true即可)

---

#### 6.7 我的待办
```dart
Future<List<SipInspectionListItem>> searchMyPendingInspections(BuildContext context, String userId)
```
- **方法**: GET
- **路径**: `/blade-pda/DcQcInspection/page`
- **参数**:
  - `tabType`: IN_PROGRESS
  - `inspectorId` - 用户ID
- **返回**: 待办检验单列表

---

### 7. 装箱打包

#### 7.1 箱子查询
```dart
Future<BoxData> boxSearch(BuildContext context, Map<String, dynamic> params)
```
- **方法**: GET
- **路径**: `/blade-bip/dc/scm/box/opt/detail`
- **参数**: `boxId` 或 `boxCode`
- **返回**: BoxData对象

---

#### 7.2 箱子创建
```dart
Future<void> boxCreate(BuildContext context, Map<String, dynamic> requestData)
```
- **方法**: POST
- **路径**: `/blade-bip/dc/scm/box/submit`
- **请求体**:
```json
{
  "boxCode": "BOX20250101001",
  "outId": "123",
  "boxType": "STANDARD"
}
```

---

#### 7.3 箱子绑定
```dart
Future<void> boxBind(BuildContext context, int? boxId, List<Map<String, dynamic>> requestData)
```
- **方法**: POST
- **路径**: `/blade-bip/dc/scm/box/opt/bind?boxId={boxId}`
- **请求体**:
```json
[
  {
    "materialCode": "M001",
    "qty": 10,
    "snCode": "SN123456"
  }
]
```

---

#### 7.4 箱子解绑
```dart
Future<void> boxUnbind(BuildContext context, Map<String, dynamic> params)
```
- **方法**: DELETE
- **路径**: `/blade-bip/dc/scm/box/binding/remove`
- **参数**: `bindingId` - 绑定记录ID

---

#### 7.5 箱子删除
```dart
Future<void> boxDelete(BuildContext context, Map<String, dynamic> queryParams)
```
- **方法**: DELETE
- **路径**: `/blade-bip/dc/scm/box/opt/remove-box`
- **参数**: `boxId` - 箱子ID

---

#### 7.6 箱子列表 (按明细或物料)
```dart
Future<List<SoOutBox>> pdaBoxList(BuildContext context, Map<String, dynamic> params)
```
- **方法**: POST
- **路径**: `/blade-pda/api/out/box/getBoxList`
- **请求体**:
```json
{
  "outId": "123",
  "materialCode": "M001"
}
```
- **返回**: SoOutBox[]

---

#### 7.7 新建箱 (PDA)
```dart
Future<void> pdaAddBox(BuildContext context, Map<String, dynamic> requestData)
```
- **方法**: POST
- **路径**: `/blade-pda/api/out/box/addBox`
- **请求体**:
```json
{
  "outId": "123",
  "boxCode": "BOX001",
  "items": [
    {
      "materialCode": "M001",
      "qty": 10
    }
  ]
}
```

---

#### 7.8 组合箱 (合并/移箱)
```dart
Future<void> pdaCombineBox(BuildContext context, Map<String, dynamic> requestData)
```
- **方法**: POST
- **路径**: `/blade-pda/api/out/box/combineBox`
- **请求体**:
```json
{
  "sourceBoxId": 1,
  "targetBoxId": 2,
  "items": ["itemId1", "itemId2"]
}
```

---

#### 7.9 绑定铭牌
```dart
Future<void> pdaBindNamePlate(BuildContext context, Map<String, dynamic> requestData)
```
- **方法**: POST
- **路径**: `/blade-pda/api/out/box/bindNamePlate`
- **请求体**:
```json
{
  "detailId": "123",
  "namePlateCode": "NP20250101001"
}
```

---

#### 7.10 打印箱子标签
```dart
Future<Map<String, dynamic>> pdaPrintBox(BuildContext context, int boxId)
```
- **方法**: GET
- **路径**: `/blade-pda/api/out/box/printBox`
- **参数**: `boxId` - 箱子ID
- **返回**: 打印数据 (传给打印机)

---

#### 7.11 删除箱 (PDA)
```dart
Future<void> pdaDeleteBox(BuildContext context, List<int> boxIdList, List<String>? materials)
```
- **方法**: POST
- **路径**: `/blade-pda/api/out/box/delBox`
- **请求体**:
```json
{
  "boxIdList": [1, 2, 3],
  "materials": ["M001", "M002"]
}
```

---

#### 7.12 备料查询/提交
```dart
// 查询
Future<Claim> claimSearch(BuildContext context, Map<String, dynamic> params)

// 提交
Future<Map> claimSubmit(BuildContext context, Map<String, dynamic> requestData)

// 确认
Future<Map> claimConfirm(BuildContext context, Map<String, dynamic> requestData)
```
- **查询路径**: `/blade-pda/requisite/search`
- **提交路径**: `/blade-pda/requisite/finish`
- **确认路径**: `/blade-pda/requisite/claimed`

---

### 8. 生产管理

#### 8.1 工序计划明细
```dart
Future<DcMopsProcessWksrVo> getMoItemDetail(BuildContext context, String planId)
```
- **方法**: GET
- **路径**: `/blade-bip/dc/mops/wksr/get-item-getail`
- **参数**: `planId` - 计划ID
- **返回**: DcMopsProcessWksrVo对象

**DcMopsProcessWksrVo结构**:
```dart
class DcMopsProcessWksrVo {
  String? planId;             // 计划ID
  String? moNo;               // 生产订单号
  String? workCenterCode;     // 工作中心
  String? processCode;        // 工序编码
  String? materialCode;       // 产品编码
  double? planQty;            // 计划数量
  double? completedQty;       // 完成数量
}
```

---

#### 8.2 保存工序报工
```dart
Future<void> saveProcessReport(BuildContext context, List<Map<String, dynamic>> voList)
```
- **方法**: POST
- **路径**: `/blade-bip/dc/mops/wksr/save-report`
- **请求体**:
```json
[
  {
    "planId": "123",
    "reportQty": 50,
    "operator": "张三",
    "workDate": "2025-01-01"
  }
]
```

---

#### 8.3 标签打印
```dart
Future<String> doPrintMaterial(BuildContext context, Map<String, dynamic> requestData)
```
- **方法**: POST
- **路径**: `/blade-pda/feign/client/pda/do-printer`
- **请求体**:
```json
{
  "materialCode": "M001",
  "qty": 10,
  "batchNo": "LOT20250101"
}
```
- **返回**: 打印任务ID

---

### 9. 物料追溯

#### 9.1 按SN查询追溯信息
```dart
Future<MaterialTrack> materialTrackLoadBySn(BuildContext context, String snCode)
```
- **方法**: GET
- **路径**: `/blade-bip/sip/track/load-by-sn`
- **参数**: `snCode` - SN码
- **返回**: MaterialTrack对象

**MaterialTrack结构**:
```dart
class MaterialTrack {
  String? snCode;             // SN码
  String? materialCode;       // 物料编码
  String? processCode;        // 当前工序
  List<TrackItem>? items;     // 追溯记录
}

class TrackItem {
  String? processCode;        // 工序
  String? operatorName;       // 操作员
  String? timestamp;          // 时间戳
  String? status;             // 状态
}
```

---

#### 9.2 批量提交完工
```dart
Future<ApiResponse> materialTrackBatchSubmit(BuildContext context, List<Map<String, dynamic>> data)
```
- **方法**: POST
- **路径**: `/blade-bip/sip/track/batch-complete-produce`
- **请求体**:
```json
[
  {
    "snCode": "SN123456",
    "processCode": "PROC001",
    "operatorId": "001",
    "qty": 1
  }
]
```

---

### 10. 仓库盘点

#### 10.1 盘点作业列表
```dart
Future<DcPage<WarehouseInventoryResult>> warehouseInventoryList(BuildContext context, Map<String, dynamic> params)
```
- **方法**: GET
- **路径**: `/blade-pda/warehouse-inventory/warehouse-inventory-list`
- **参数**:
  - `current`: 1
  - `size`: 20
  - `status` - 状态 (可选)
- **返回**: 分页的盘点作业列表

---

#### 10.2 盘点单明细
```dart
Future<DcPage<InventoryCheckInputDetail>> warehouseInventoryDetail(BuildContext context, Map<String, dynamic> params)
```
- **方法**: GET
- **路径**: `/blade-pda/warehouse-inventory/warehouse-inventory-detail`
- **参数**:
  - `planId` - 盘点计划ID
  - `current`: 1
  - `size`: 100
- **返回**: 分页的盘点明细

**InventoryCheckInputDetail结构**:
```dart
class InventoryCheckInputDetail {
  String? detailId;           // 明细ID
  String? materialCode;       // 物料编码
  String? materialName;       // 物料名称
  String? stockLocationCode;  // 库位
  double? bookQty;            // 账面数量
  double? checkedQty;         // 盘点数量
  String? status;             // 状态
}
```

---

#### 10.3 提交盘点数据
```dart
Future<void> submitCheckData(BuildContext context, List<InventoryCheckInputDetail> items)
```
- **方法**: POST
- **路径**: `/blade-pda/warehouse-inventory/submmit-check-data`
- **请求体**: InventoryCheckInputDetail[] (toJson)

---

#### 10.4 获取已盘点数据
```dart
Future<List<InventoryCheckInputDetail>> getCheckedData(BuildContext context, int planId)
```
- **方法**: GET
- **路径**: `/blade-pda/warehouse-inventory/checked-data?planId={planId}`
- **返回**: 已盘点数据列表

---

### 11. 单据审批

#### 11.1 查询单据
```dart
Future<List<DocumentEntity>> queryDocuments(BuildContext context, Map<String, String> params)
```
- **方法**: GET
- **路径**: `/blade-pda/api/document/query`
- **参数**:
  - `docType` - 单据类型
  - `status` - 状态
- **返回**: DocumentEntity[]

---

#### 11.2 提交单据审核
```dart
Future<String> submitDocuments(BuildContext context, Map<String, dynamic> requestData)
```
- **方法**: POST
- **路径**: `/blade-pda/api/document/submit`
- **请求体**:
```json
{
  "docId": "123",
  "action": "APPROVE",
  "remark": "同意"
}
```

---

### 12. 辅助功能

#### 12.1 获取字典
```dart
Future<List<dynamic>> getDictionary(BuildContext context, String code)
```
- **方法**: GET
- **路径**: `/blade-system/dict-biz/dictionary`
- **参数**: `code` - 字典编码
- **返回**: 字典项列表

**使用场景**:
- 质检类型列表
- 库位类型列表
- 工序列表
- 等等...

---

## 总结

### API调用最佳实践

1. **统一错误处理**
```dart
final data = await Api().stockSearch(context, params,
  failed: (response) {
    DialogUtils.showError(response.msg);
  }
);
```

2. **使用回调**
```dart
await Api().deliverySubmit(context, requestData,
  success: (response) {
    DialogUtils.showSuccess('提交成功');
  },
  failed: (response) {
    DialogUtils.showError(response.msg);
  }
);
```

3. **Token自动管理**
```dart
// Token由ApiUtils自动管理,无需手动处理
// 401错误会自动刷新Token并重试
```

4. **并发请求**
```dart
final results = await Future.wait([
  Api().stockSearch(context, params1),
  Api().deliverySearch(context, params2),
]);
```

---

**相关文档**:
- [项目概览](./01-项目概览.md)
- [数据模型字典](./03-数据模型字典.md)
- [业务模块手册](./04-业务模块手册.md)

---

**文档维护**: AI知识库 | 最后更新: 2025-12-27
