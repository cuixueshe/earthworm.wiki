## 1. 清空掉 Docker 里面所有的数据 Volumes

![1712924416987.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712924416987.png)

```bash
pnpm docker:down
```

> 执行结果

![](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/20240412202140.png)

## 2. 启动 Docker-compose

这一步可能需要等待一下 Logto/postgress 的镜像，可能有点慢，可以配置一下 docker 镜像源：[Docker Hub 镜像加速配置](https://too.st/9rP)

```bash
pnpm docker:start
```

> 执行结果

![](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/20240412202845.png)

## 3. 启动服务看看 👀

```bash
# 创建数据库表结构
pnpm db:init

# 上传数据
pnpm db:upload

# 启动后端服务
pnpm dev:serve

# 启动前端服务
pnpm dev:client
```

## 4. 根据示例文件配置 env 文件（新）

关于 `.env.example` 部分变量说明

![1712927166302.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927166302.png)

需要将这两个文件内容复制到对应目录下的 `.env` 文件中，提供命令如下

```bash
# 后端
cp apps/api/.env.example apps/api/.env

# 前端
cp apps/client/.env.example apps/client/.env
```

## 5. 注册 Logto 控制台管理用户

此时我们点击页面中的登录按钮会跳转到这个页面，显示了一些错误，代表着让我们去配置一下

![1712925535005.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712925535005.png)

访问地址：http://localhost:3011/

### 首页

**TODO**：等小伙伴补一张首页的图（中间区域有个紫色按钮，点击之后去注册页的），重新清除数据配置一遍有点麻烦…… 😮

### 注册页

必须从首页跳转过来，不要直接访问

![1712925724038.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712925724038.png)

输入用户名 + 对应的密码注册一个账号（需要注意密码需添加字母，不然会被认为太简单无法注册）

![1712925836734.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712925836734.png)

### 配置页面

先切中文（因为英文看不懂 😢

![1712926029628.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712926029628.png)

## 6. 创建 API 资源

点击左侧 API 资源然后创建

![1712933145000.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712933145000.png)

从 `apps/api/.env` 中将 `BACKEND_ENDPOINT` 参数中的值填入下面的 **API Identifier** 即可

![1712929579464.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712929579464.png)

## 7. 创建 Logto 前端应用

### 构建应用

找 **Vue** 应用开始构建

![1712926336778.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712926336778.png)

这里不用管，直接点完成

![1712926387675.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712926387675.png)

然后你点击 **全部应用** 中会看到多了一个应用

![1712927434604.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927434604.png)

### 将 Logto 页面对应参数设置到 `apps/client/.env` 文件中

- `App ID` → `LOGTO_APP_ID`

![1712927512555.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927512555.png)

### 将 env 文件对应参数设置到 Logto

- `LOGTO_SIGN_IN_REDIRECT_URI` → 重定向 URIs
- `LOGTO_SIGN_OUT_REDIRECT_URI` → 退出登录后重定向 URIs

![1712928382489.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712928382489.png)

**注意**：改完之后别忘记保存更改！

至此，前端部分配置完成 🎉

## 8. 创建 Logto 后端应用

### 构建应用

找 **MACHINE-TO-MACHINE** 开始构建

![1712927621139.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927621139.png)

这一步和前端应用创建差不多，输入之后完成就行

![1712927785070.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927785070.png)

来到应用详情页

![1712927838413.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712927838413.png)

### 将 Logto 参数设置到 `apps/api/.env` 中

- 应用 ID → `LOGTO_CLIENT_ID`
- 应用密钥 → `LOGTO_CLIENT_SECRET`

![1712928155542.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712928155542.png)

## 9. 创建一个管理员角色

> 注意别漏掉步骤

![1712928633391.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712928633391.png)

给 **admin** 角色分配刚刚创建的 **后端应用** 权限

![1712928711243.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712928711243.png)

## 10. 重新启动后端 + 前端服务

点击登录后看到下方页面则视为配置成功~ 🎉

![1712929901698.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712929901698.png)

可以测试一下对应的注册和登录

关于所有的用户可以在 **管理控制台页面** 的这个地方查看

![1712931035305.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712931035305.png)
