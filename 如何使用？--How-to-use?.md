
# 如何使用？/ How to use?
为了使用此项目并为丁真租号玩做出贡献，我们需要将它部署在生产环境里，这里介绍几种方法。

To use this project and contribute to Dingzhen Rent Account, we need to deploy it in a production environment. Here are several methods.

请在使用此项目前先clone到本地。

Please clone the project locally before using.

## 直接使用 NodeJS / Using NodeJS Directly
此项目对[nodejs](https://nodejs.org/zh-cn)版本需求不高，使用lts版本即可，可以查看nodejs官网来安装nodejs。

The project doesn't require a specific NodeJS version; LTS is sufficient. You can check the [NodeJS](https://nodejs.org/en) website for installation.


```
npm install
node index.js
```

这样即可开启服务，请记得配置config以及使用类似screen等工具来保持后台运行。

This will start the service. Remember to configure the config and use tools like screen to keep it running in the background.

## 使用Docker / Using Docker
本仓库内已有dockerfile，请按需修改通过dockerfile启动此项目的命令，此处不赘述。

There is a Dockerfile in the repository. Modify it as needed to start the project with Docker; details are omitted here.