# 音乐网站API接口规范文档

## 1. 接口基础信息

- **基础URL**: 通过环境变量 `NODE_HOST` 配置
- **请求超时**: 5000ms
- **跨域设置**: 支持跨域请求 (`withCredentials: true`)
- **Content-Type**: `application/x-www-form-urlencoded;charset=UTF-8`

## 2. 响应格式规范

所有API响应遵循统一格式：

```json
{
  "success": true,      // 请求是否成功
  "message": "",       // 响应消息
  "type": "",          // 消息类型(success/error/info等)
  "data": {}           // 响应数据，可以是对象或数组
}
```

## 3. 用户相关API

### 3.1 用户登录

- **接口路径**: `/user/login/status`
- **请求方法**: POST
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |-------|------|------|------|
  | username | String | 是 | 用户名 |
  | password | String | 是 | 密码 |
- **响应数据**: 用户信息对象

### 3.2 邮箱登录

- **接口路径**: `/user/email/status`
- **请求方法**: POST
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |-------|------|------|------|
  | email | String | 是 | 邮箱地址 |
  | password | String | 是 | 密码 |
- **响应数据**: 用户信息对象

### 3.3 用户注册

- **接口路径**: `/user/add`
- **请求方法**: POST
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |-------|------|------|------|
  | username | String | 是 | 用户名 |
  | password | String | 是 | 密码 |
  | sex | Number | 否 | 性别(0女/1男/2保密) |
  | phoneNum | String | 否 | 手机号 |
  | email | String | 否 | 邮箱 |
  | birth | Date | 否 | 生日 |
  | introduction | String | 否 | 个人简介 |
  | location | String | 否 | 地区 |
- **响应数据**: 注册结果信息

### 3.4 更新用户信息

- **接口路径**: `/user/update`
- **请求方法**: POST
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |-------|------|------|------|
  | id | Number | 是 | 用户ID |
  | username | String | 是 | 用户名 |
  | sex | Number | 否 | 性别 |
  | phoneNum | String | 否 | 手机号 |
  | email | String | 否 | 邮箱 |
  | birth | Date | 否 | 生日 |
  | introduction | String | 否 | 个人简介 |
  | location | String | 否 | 地区 |
- **响应数据**: 更新结果信息

### 3.5 更新密码

- **接口路径**: `/user/updatePassword`
- **请求方法**: POST
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |-------|------|------|------|
  | id | Number | 是 | 用户ID |
  | username | String | 是 | 用户名 |
  | oldPassword | String | 是 | 旧密码 |
  | password | String | 是 | 新密码 |
- **响应数据**: 更新结果信息

### 3.6 获取用户详情

- **接口路径**: `/user/detail`
- **请求方法**: GET
- **请求参数**: `?id=用户ID`
- **响应数据**: 用户详细信息数组

### 3.7 上传用户头像

- **接口路径**: `/user/avatar/update`
- **请求方法**: 文件上传(POST)
- **请求参数**: `?id=用户ID`
- **响应数据**: 上传结果信息

## 4. 歌单相关API

### 4.1 获取全部歌单

- **接口路径**: `/songList`
- **请求方法**: GET
- **请求参数**: 无
- **响应数据**: 歌单列表

### 4.2 按风格获取歌单

- **接口路径**: `/songList/style/detail`
- **请求方法**: GET
- **请求参数**: `?style=风格名称`
- **响应数据**: 指定风格的歌单列表

### 4.3 按标题搜索歌单

- **接口路径**: `/songList/likeTitle/detail`
- **请求方法**: GET
- **请求参数**: `?title=关键词`
- **响应数据**: 标题包含关键词的歌单列表

### 4.4 获取歌单歌曲

- **接口路径**: `/listSong/detail`
- **请求方法**: GET
- **请求参数**: `?songListId=歌单ID`
- **响应数据**: 指定歌单中的歌曲列表

## 5. 歌手相关API

### 5.1 获取所有歌手

- **接口路径**: `/singer`
- **请求方法**: GET
- **请求参数**: 无
- **响应数据**: 歌手列表

### 5.2 按性别获取歌手

- **接口路径**: `/singer/sex/detail`
- **请求方法**: GET
- **请求参数**: `?sex=性别(0女/1男/2组合/3乐队)`
- **响应数据**: 指定性别的歌手列表

## 6. 收藏相关API

### 6.1 获取用户收藏列表

- **接口路径**: `/collection/detail`
- **请求方法**: GET
- **请求参数**: `?userId=用户ID`
- **响应数据**: 用户收藏列表

### 6.2 添加收藏

- **接口路径**: `/collection/add`
- **请求方法**: POST
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |-------|------|------|------|
  | userId | Number | 是 | 用户ID |
  | type | Number | 是 | 收藏类型(0歌曲/1歌单) |
  | songId | Number | 是 | 歌曲或歌单ID |
- **响应数据**: 添加结果信息

### 6.3 删除收藏

- **接口路径**: `/collection/delete`
- **请求方法**: DELETE
- **请求参数**: `?userId=用户ID&&songId=歌曲ID`
- **响应数据**: 删除结果信息

### 6.4 检查是否已收藏

- **接口路径**: `/collection/status`
- **请求方法**: POST
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |-------|------|------|------|
  | userId | Number | 是 | 用户ID |
  | type | Number | 是 | 收藏类型 |
  | songId | Number | 是 | 歌曲或歌单ID |
- **响应数据**: 是否已收藏的状态

## 7. 评分相关API

### 7.1 提交评分

- **接口路径**: `/rankList/add`
- **请求方法**: POST
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |-------|------|------|------|
  | songListId | Number | 是 | 歌单ID |
  | consumerId | Number | 是 | 用户ID |
  | score | Number | 是 | 评分值 |
- **响应数据**: 评分结果信息

### 7.2 获取歌单评分

- **接口路径**: `/rankList`
- **请求方法**: GET
- **请求参数**: `?songListId=歌单ID`
- **响应数据**: 歌单评分信息

### 7.3 获取用户歌单评分

- **接口路径**: `/rankList/user`
- **请求方法**: GET
- **请求参数**: `?consumerId=用户ID&songListId=歌单ID`
- **响应数据**: 用户对指定歌单的评分

## 8. 评论相关API

### 8.1 添加评论

- **接口路径**: `/comment/add`
- **请求方法**: POST
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |-------|------|------|------|
  | userId | Number | 是 | 用户ID |
  | content | String | 是 | 评论内容 |
  | songId | Number | 否 | 歌曲ID |
  | songListId | Number | 否 | 歌单ID |
  | nowType | Number | 是 | 评论类型(0歌曲/1歌单) |
- **响应数据**: 添加结果信息

### 8.2 删除评论

- **接口路径**: `/comment/delete`
- **请求方法**: GET
- **请求参数**: `?id=评论ID`
- **响应数据**: 删除结果信息

### 8.3 点赞评论

- **接口路径**: `/comment/like`
- **请求方法**: POST
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |-------|------|------|------|
  | id | Number | 是 | 评论ID |
  | up | Number | 是 | 点赞数 |
- **响应数据**: 点赞结果信息

### 8.4 获取评论列表

- **接口路径**:
  - 歌单评论: `/comment/songList/detail?songListId=歌单ID`
  - 歌曲评论: `/comment/song/detail?songId=歌曲ID`
- **请求方法**: GET
- **请求参数**: `?type=类型&ID=对应ID`
- **响应数据**: 评论列表

## 9. 歌曲相关API

### 9.1 获取歌曲详情

- **接口路径**: `/song/detail`
- **请求方法**: GET
- **请求参数**: `?id=歌曲ID`
- **响应数据**: 歌曲详细信息

### 9.2 获取歌手歌曲

- **接口路径**: `/song/singer/detail`
- **请求方法**: GET
- **请求参数**: `?singerId=歌手ID`
- **响应数据**: 指定歌手的歌曲列表

### 9.3 按歌手名搜索歌曲

- **接口路径**: `/song/singerName/detail`
- **请求方法**: GET
- **请求参数**: `?name=歌手名`
- **响应数据**: 指定歌手的歌曲列表

### 9.4 下载音乐

- **接口路径**: `具体音乐文件URL`
- **请求方法**: GET
- **请求参数**: 无
- **响应数据**: 音乐文件(blob)

## 10. 点赞支持相关API

### 10.1 检查是否已点赞

- **接口路径**: `/userSupport/test`
- **请求方法**: POST
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |-------|------|------|------|
  | commentId | Number | 是 | 评论ID |
  | userId | Number | 是 | 用户ID |
- **响应数据**: 是否已点赞的状态

### 10.2 删除点赞记录

- **接口路径**: `/userSupport/delete`
- **请求方法**: POST
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |-------|------|------|------|
  | commentId | Number | 是 | 评论ID |
  | userId | Number | 是 | 用户ID |
- **响应数据**: 删除结果信息

### 10.3 添加点赞记录

- **接口路径**: `/userSupport/insert`
- **请求方法**: POST
- **请求参数**:
  | 参数名 | 类型 | 必填 | 说明 |
  |-------|------|------|------|
  | commentId | Number | 是 | 评论ID |
  | userId | Number | 是 | 用户ID |
- **响应数据**: 添加结果信息

## 11. 轮播图相关API

### 11.1 获取所有轮播图

- **接口路径**: `/banner/getAllBanner`
- **请求方法**: GET
- **请求参数**: 无
- **响应数据**: 轮播图列表

## 12. 错误处理

系统会对以下HTTP状态码进行特殊处理：

- **401**: 未登录状态，将重定向到首页
- **403**: 权限不足，提示后重定向到首页
- **404**: 请求不存在的资源

## 13. 数据模型

### User (用户)
```typescript
interface User {
  id: number;
  username: string;
  password?: string;
  sex: number;
  phoneNum: string;
  email: string;
  birth: Date;
  introduction: string;
  location: string;
  avator: string;
  createTime: Date;
  updateTime: Date;
}
```

### SongList (歌单)
```typescript
interface SongList {
  id: number;
  title: string;
  pic: string;
  introduction: string;
  style: string;
  createTime: Date;
  updateTime: Date;
}
```

### Singer (歌手)
```typescript
interface Singer {
  id: number;
  name: string;
  pic: string;
  sex: number;
  location: string;
  introduction: string;
  birth: Date;
  createTime: Date;
  updateTime: Date;
}
```

### Song (歌曲)
```typescript
interface Song {
  id: number;
  singerId: number;
  name: string;
  introduction: string;
  pic: string;
  lyric: string;
  url: string;
  createTime: Date;
  updateTime: Date;
}
```

### Comment (评论)
```typescript
interface Comment {
  id: number;
  userId: number;
  content: string;
  songId?: number;
  songListId?: number;
  type: number;
  createTime: Date;
  up: number;
}
```

### Banner (轮播图)
```typescript
interface Banner {
  id: number;
  pic: string;
  url: string;
  createTime: Date;
  updateTime: Date;
}
```