# keepwork服务docker化

## 概要

目前keepwork服务分为三种环境:dev,test,rls

三种环境使用不同的端口，全部部署在252这台服务器上；现在将服务的部署做一些变更，使得各个环境有更好的隔离，也减轻线上服务器的压力

主要改动：
- 三种环境的服务全部用docker封装
- dev,test服务迁移出线上服务器，只保留rls在线上
- 所有代码的更新通过jenkins ci来管理


## CI流程图

![ci flow](./images/keepwork-docker-ci-flow.png)
