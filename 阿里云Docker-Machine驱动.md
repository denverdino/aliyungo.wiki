### 欢迎使用阿里云Docker Machine驱动

Docker Machine是一个可以帮助开发者在自己本地电脑或云服务提供商的平台创建Docker运行环境的的应用工具。阿里云ECS Driver是对Docker Machine的扩展，大大简化了在阿里云环境下Docker部署，极大的方便了开发者管理分布式Docker主机。


#### 通过Docker Machine和阿里云ECS Driver您可以

##### 1. 快速创建
通过简单的安装配置，您就可以在阿里云上自动创建Docker主机环境，或是Docker集群

##### 2. 统一体验
可以统一通过Docker Machine工具管理云端和本地Docker主机

##### 3. 无缝集成
和阿里云容器Hub, 阿里云容器服务无缝集成，提供完整的容器开发体验


### 安装Docker Machine和阿里云ECS驱动

----
##### 1. 安装Docker Machine

最简单的办法是需要安装Docker开发工具箱[docker-toolbox](https://www.docker.com/docker-toolbox), 这是docker的工具包，包含了Docker Engine, Docker Machine在内的一系列工具。

如果你需要单独安装Docker Machine可以参考官方的安装文档 [Install Docker Machine](http://docs.docker.com/machine/install-machine/)。

##### 2. 获取ECS Driver

你可以直接从下载阿里云ECS Driver编译结果，这些版本是基于Docker Machine的0.5开发版的基础上自动编译完成的：

    * Windows 64bit: [docker-machine-driver-aliyunecs_windows-amd64.tgz](https://drone.io/github.com/denverdino/machine/files/driver/docker-machine-driver-aliyunecs_windows-amd64.tgz)
    * Linux 64bit: [docker-machine-driver-aliyunecs_linux-amd64.tgz](https://drone.io/github.com/denverdino/machine/files/driver/docker-machine-driver-aliyunecs_linux-amd64.tgz)
    * Mac OSX 64bit: [docker-machine-driver-aliyunecs_darwin-amd64.tgz](https://drone.io/github.com/denverdino/machine/files/driver/docker-machine-driver-aliyunecs_darwin-amd64.tgz)


##### 3. 安装ECS Driver

    Docker Machine要求Driver的binary在系统路径（Mac OSX为例就是$PATH包含的路径）下即可，这样Docker Machine可以直接访问到。
    Mac OSX下安装命令其实就是将driver的binary拷贝到了/usr/local/bin目录下，Mac OSX下的命令如下所示：
    
    ```
    mkdir docker-machine
    # Download and unzip Aliyun ECS driver
    curl -L https://drone.io/github.com/denverdino/machine/files/driver/docker-machine-driver-aliyunecs_darwin-amd64.tgz >driver-aliyunecs.tgz && tar xzvf driver-aliyunecs.tgz && rm driver-aliyunecs.tgz
    mv docker-machine/* /usr/local/bin
    ```

### 使用Docker Machine ECS Driver
----
1. 配置环境变量 （TODO 修改Docker Mirror地址）

    通过配置环境变量，可以简化Docker Machine命令里每次都要用到的参数，环境变量参考配置如下：
    
    ```
    export DEBUG=true 
    export ECS_ACCESS_KEY_ID=<your_access_key_id> 
    export ECS_ACCESS_KEY_SECRET=<your_access_key_secret> 
    export ECS_REGION=cn-qingdao 
    export ECS_SSH_PASSWORD=just4test 
    export MACHINE_DOCKER_INSTALL_URL=http://repo.aliyun.com/docker-engine/mirrors.html
    # Optional for testing with VPC
    export ECS_VPC_ID=<your_vpc_id>
    export ECS_VSWITCH_ID=<your_vswitchid>
    ```
    
    注1：由于Docker Engine的官方repo在国内访问非常不稳定，MACHINE_DOCKER_INSTALL_URL这个环境变量请一定配置到如上所示的阿里云镜像站点，否则可能在创建机器时出现Error Creating machine: Error running provisioning: error installing docker之类的错误。在阿里云内网可以使用 http://repo.aliyun.com/docker-engine/mirrors-intranet.html 作为Docker Engine的安装镜像
    注2：如果没有VPC相关配置，请不要配置ECS_VPC_ID和ECS_VSWITCH_ID这两个环境变量。
    
2. 使用ECS Driver来创建与删除ECS机器
    
    由于已经配置过环境变量，大部分参数使用环境变量默认就可以了，创建一台带有docker环境的ecs虚拟机的命令如下：
    
    ```docker-machine create -d aliyunecs dev1```
    
    示例屏幕输出结果如下：
    
    ```
    $ docker-machine create -d aliyunecs dev1
    Running pre-create checks...
    Creating machine...
    Waiting for machine to be running, this may take a few minutes...
    Machine is running, waiting for SSH to be available...
    Detecting operating system of created instance...
    Provisioning created instance...
    Copying certs to the local machine directory...
    Copying certs to the remote machine...
    Setting Docker configuration on the remote daemon...
    To see how to connect Docker to this machine, run: docker-machine env dev1
    ```
    
    可以使用docker-machine ls命令查看创建的包含docker环境的机器的情况：
    
    ```
    $ docker-machine ls
    NAME      ACTIVE   DRIVER       STATE     URL                         SWARM
    dev1      -        aliyunecs    Running   tcp://1.2.7.2:9376    
    ```
    
    使用docker-machine kill命令停止此机器，并查看机器状态
    ```
    $ docker-machine kill dev1
    $ docker-machine ls
    NAME   ACTIVE   DRIVER      STATE     URL                        SWARM
    dev1   -        aliyunecs   Stopped   tcp://1.2.7.2:9376
    ```  
    
    使用docker-machine rm命令删除此机器（也可以不经过kill直接rm），并查看机器信息
    
    ```
    $ docker-machine rm dev1
    Successfully removed dev1
    $ docker-machine ls
    NAME   ACTIVE   DRIVER   STATE   URL   SWARM
    ```
    更多docker-machine命令可以参考官方[machine subcommands reference](http://docs.docker.com/machine/reference/)
    
    
3. ECS Driver支持的命令参数
    
    可以使用如下命令来显示所有可能的配置参数
    
    ```docker-machine create -d aliyunecs```
    
    ECS Driver支持的命令参数部分如下所示（参考[drivers/aliyun.md](https://github.com/denverdino/machine/blob/master/docs/drivers/aliyun.md)）：
    
    Options:
    
     - `--aliyunecs-access-key-id`: **required** Your access key ID for the Aliyun ECS API.（阿里云AccessKeyId，默认使用环境变量里的ECS_ACCESS_KEY_ID）
     - `--aliyunecs-access-key-secret`: **required** Your secret access key for the Aliyun ECS API.（阿里云AccessKeySecret，默认使用环境变量里的ECS_ACCESS_KEY_SECRET）
     - `--aliyunecs-disk-size`: The data disk size for /var/lib/docker (in GB)
     - `--aliyunecs-tag`: Tag for the instance.
     - `--aliyunecs-vpc-id`: Your VPC ID to launch the instance in. (required for VPC network only)
     - `--aliyunecs-vswitch-id`: Your VSwitch ID to launch the instance with. (required for VPC network only)
     - `--aliyunecs-zone`: The availabilty zone to launch the instance
    
    以上配置参数需要对阿里云的ECS产品API有一定的了解，可以查看[ECS产品API文档](https://docs.aliyun.com/#/pub/ecs/open-api/summary)。
    有兴趣的话还可以扩展阅读一下 [AliyunCLI](http://develop.aliyun.com/command/cli)，使用此CLI可以方便的用命令行与ECS直接交互。
    
总结
----

本文简单介绍了Docker Machine ECS Driver的使用方法和相关知识，演示了通过ECS Driver创建ECS机器与删除ECS机器的过程，希望能帮助大家了解Docker Machine，了解ECS。

如果你有任何建议或意见，或是在使用过程中发现了什么问题欢迎发信给作者（weiyuan.yl@alibaba-inc.com），或者在Github上与作者沟通。

如果你希望对ECS driver进行定制修改，可以从Github直接获取源代码并编译包含ECS driver的Docker Machine。 地址：https://github.com/denverdino/machine

