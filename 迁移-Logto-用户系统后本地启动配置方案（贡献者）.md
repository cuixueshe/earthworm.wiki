## 前言

> 第 6 步的创建 API 资源更新了变量，需要添加一下 env 变量

有部分小伙伴分不清下面两个 Logto 地址的作用，简单说明一下

- http://localhost:3010/ - 给用户使用，只有在首页点击登录用才能访问，因为需要携带 token 信息校验，相当于我们之前的 **登录/注册** 页面
- http://localhost:3011/ - 给管理员使用，只能注册一个账号，有对应的配置后台，可以管理上面用户信息还有对应的应用

## 1. 删除 Docker Volumes

打开 Docker Desktop → Volumes

> 之前存储在本地的 Volumes 数据 **earthworm_data**

![1712924416987.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712924416987.png)

执行命令

```bash
pnpm docker:down
```

执行结果

> earthworm_data 被删除掉了

![](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/20240412202140.png)

## 2. 启动 Docker Compose

需要等待安装 Logto/postgress 的镜像，可能会有点慢，参考配置一下镜像源会快很多：[Docker Hub 镜像加速配置](https://too.st/9rP)

```bash
pnpm docker:start
```

执行结果

![](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/20240412202845.png)

## 3. 创建 MySQL 并上传数据

```bash
# 创建数据库表结构
pnpm db:init

# 上传数据
pnpm db:upload
```

## 4. 配置 env 文件（新）

关于两个 `.env.example` 示例文件部分变量简单说明

![1712927166302.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927166302.png)

需要将这两个文件内容复制到对应目录下的 `.env` 文件中，提供命令如下：

```bash
# 后端
cp apps/api/.env.example apps/api/.env

# 前端
cp apps/client/.env.example apps/client/.env
```

## 5. 注册 Logto 控制台管理用户

这是管理用户不是普通用户哦~ 访问地址：http://localhost:3011/

### 首页

点击 **Create account** 按钮去创建一个账号

![1712982200571.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712982200571.png)

### 注册页

必须从首页跳转过来，不要直接访问（否则会 404

![1712925724038.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712925724038.png)

输入用户名 + 密码注册一个账号

> 密码要稍微复杂一点，不过貌似 QQ 也行 ^-^

![1712925836734.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712925836734.png)

### 配置页面

先切中文！（因为英文看不懂 😢，其实我是看得懂的，主要还是怕一些小伙伴看不懂 [手动狗头]

![1712926029628.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712926029628.png)

## 6. 创建 API 资源

### 创建 API

点击左侧 **API 资源** 创建

![1712933145000.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712933145000.png)

### 配置 Logto API Identifier

- `BACKEND_ENDPOINT` → **API Identifier**

![1712929579464.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712929579464.png)

### 配置 `apps/api/.env` 文件（2024-04-13 新增变量）

前面已经配置好的小伙伴也需要配置一下这步哦~ 😊

![1712987005566.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712987005566.png)

- Logto Management API → `LOGTO_M2M_API`

![1712987146956.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712987146956.png)

至此 API 资源部分配置完成 🎉

## 7. 创建 Logto 前端应用

### 构建应用

可以选择构建一个 **Vue** 应用

![1712926336778.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712926336778.png)

直接点 **完成**

![1712926387675.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712926387675.png)

### 配置 `apps/client/.env` 文件

点击左侧 **全部应用** 会看到多了一个应用，复制 App ID

![1712927434604.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927434604.png)

- `App ID` → `LOGTO_APP_ID`

![1712927512555.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927512555.png)

### 配置 Logto URI

- `LOGTO_SIGN_IN_REDIRECT_URI` → 重定向 URIs
- `LOGTO_SIGN_OUT_REDIRECT_URI` → 退出登录后重定向 URIs

![1712928382489.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712928382489.png)

**注意**：别忘记要保存更改了哈！至此前端部分配置完成 🎉

## 8. 创建 Logto 后端应用

### 构建应用

找 **MACHINE-TO-MACHINE** 开始构建

![1712927621139.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927621139.png)

和前端应用创建差不多，输入内容后点击完成就好了

![1712927785070.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927785070.png)

### 配置 `apps/api/.env` 文件

点击刚刚创建的后端应用，来到应用详情页，复制下面参数值到文件内容中

![1712927838413.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927838413.png)

- 应用 ID → `LOGTO_CLIENT_ID`
- 应用密钥 → `LOGTO_CLIENT_SECRET`

![1712928155542.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712928155542.png)

至此后端应用部分配置完成 🎉

## 9. 创建管理员

创建管理员并设置权限

![1712928633391.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712928633391.png)

给 **admin** 角色分配刚刚创建的 **后端应用**

![1712928711243.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712928711243.png)

## 10. 重新启动后端 + 前端服务

```bash
# 启动后端服务
pnpm dev:serve

# 启动前端服务
pnpm dev:client
```

来到首页，点击导航栏右上角的 **登录** 按钮后看到下面的页面则视为配置成功 🎉

![1712929901698.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712929901698.png)

可以测试一下对应的注册和登录

后续注册的用户可以在 **管理控制台页面** 的 **用户管理** 查看

![1712931035305.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712931035305.png)](<## 前言

%3E 第 6 步的创建 API 资源添加了新变量，需要更新下 env 文件

有部分小伙伴分不清下面两个 Logto 地址的作用，简单说明一下

- http://localhost:3010/ - 给用户使用，只有在首页点击登录用才能访问，因为需要携带 token 信息校验，相当于我们之前的 **登录/注册** 页面
- http://localhost:3011/ - 给管理员使用，只能注册一个账号，有对应的配置后台，可以管理上面用户信息还有对应的应用

## 1. 删除 Docker Volumes

打开 Docker Desktop → Volumes

> 之前存储在本地的 Volumes 数据 **earthworm_data**

![1712924416987.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712924416987.png)

执行命令

```bash
pnpm docker:down
```

执行结果

> earthworm_data 被删除掉了

![](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/20240412202140.png)

## 2. 启动 Docker Compose

需要等待安装 Logto/postgress 的镜像，可能会有点慢，参考配置一下镜像源会快很多：[Docker Hub 镜像加速配置](https://too.st/9rP)

```bash
pnpm docker:start
```

执行结果

![](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/20240412202845.png)

## 3. 创建 MySQL 并上传数据

```bash
# 创建数据库表结构
pnpm db:init

# 上传数据
pnpm db:upload
```

## 4. 配置 env 文件（新）

关于两个 `.env.example` 示例文件部分变量简单说明

![1712927166302.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927166302.png)

需要将这两个文件内容复制到对应目录下的 `.env` 文件中，提供命令如下：

```bash
# 后端
cp apps/api/.env.example apps/api/.env

# 前端
cp apps/client/.env.example apps/client/.env
```

## 5. 注册 Logto 控制台管理用户

这是管理用户不是普通用户哦~ 访问地址：http://localhost:3011/

### 首页

点击 **Create account** 按钮去创建一个账号

![1712982200571.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712982200571.png)

### 注册页

必须从首页跳转过来，不要直接访问（否则会 404

![1712925724038.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712925724038.png)

输入用户名 + 密码注册一个账号

> 密码要稍微复杂一点，不过貌似 QQ 也行 ^-^

![1712925836734.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712925836734.png)

### 配置页面

先切中文！（因为英文看不懂 😢，其实我是看得懂的，主要还是怕一些小伙伴看不懂 [手动狗头]

![1712926029628.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712926029628.png)

## 6. 创建 API 资源

### 创建 API

点击左侧 **API 资源** 创建

![1712933145000.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712933145000.png)

### 配置 Logto API Identifier

- `BACKEND_ENDPOINT` → **API Identifier**

![1712929579464.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712929579464.png)

### 配置 `apps/api/.env` 文件（2024-04-13 新增变量）

前面已经配置好的小伙伴也需要配置一下这步哦~ 😊

![1712987005566.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712987005566.png)

- Logto Management API → `LOGTO_M2M_API`

![1712987146956.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712987146956.png)

至此 API 资源部分配置完成 🎉

## 7. 创建 Logto 前端应用

### 构建应用

可以选择构建一个 **Vue** 应用

![1712926336778.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712926336778.png)

直接点 **完成**

![1712926387675.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712926387675.png)

### 配置 `apps/client/.env` 文件

点击左侧 **全部应用** 会看到多了一个应用，复制 App ID

![1712927434604.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927434604.png)

- `App ID` → `LOGTO_APP_ID`

![1712927512555.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927512555.png)

### 配置 Logto URI

- `LOGTO_SIGN_IN_REDIRECT_URI` → 重定向 URIs
- `LOGTO_SIGN_OUT_REDIRECT_URI` → 退出登录后重定向 URIs

![1712928382489.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712928382489.png)

**注意**：别忘记要保存更改了哈！至此前端部分配置完成 🎉

## 8. 创建 Logto 后端应用

### 构建应用

找 **MACHINE-TO-MACHINE** 开始构建

![1712927621139.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927621139.png)

和前端应用创建差不多，输入内容后点击完成就好了

![1712927785070.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927785070.png)

### 配置 `apps/api/.env` 文件

点击刚刚创建的后端应用，来到应用详情页，复制下面参数值到文件内容中

![1712927838413.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927838413.png)

- 应用 ID → `LOGTO_CLIENT_ID`
- 应用密钥 → `LOGTO_CLIENT_SECRET`

![1712928155542.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712928155542.png)

至此后端应用部分配置完成 🎉

## 9. 创建管理员

创建管理员并设置权限

![1712928633391.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712928633391.png)

给 **admin** 角色分配刚刚创建的 **后端应用**

![1712928711243.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712928711243.png)

## 10. 重新启动后端 + 前端服务

```bash
# 启动后端服务
pnpm dev:serve

# 启动前端服务
pnpm dev:client
```

来到首页，点击导航栏右上角的 **登录** 按钮后看到下面的页面则视为配置成功 🎉

![1712929901698.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712929901698.png)

可以测试一下对应的注册和登录

后续注册的用户可以在 **管理控制台页面** 的 **用户管理** 查看

![1712931035305.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712931035305.png)
