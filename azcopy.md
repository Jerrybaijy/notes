---
title: azcopy
author: Jerry.Baijy
tags:
  - dev
  - software
  - download
  - azure
---

# Overview

[**AzCopy**](https://learn.microsoft.com/zh-cn/azure/storage/common/storage-use-azcopy-v10) 是一个命令行实用工具，可用于向/从存储帐户复制数据，或者在存储帐户之间复制数据。

最初使用它的原因是，使用迅雷下载 GitHub Actions 的构建产物 `macOS_Tahoe_26.7.3.iso` 时，极其容易失败（下载链接有效期仅10分钟）。

AzCopy 的下载速度非常快，几乎可以跑满带宽，一次性成功。

# Install

1. [从官网下载压缩包](https://learn.microsoft.com/zh-cn/azure/storage/common/storage-use-azcopy-v10#download-a-portable-binary)

2. 解压压缩包，将解压目录复制到 `C:\Program Files\` 目录。

    > [!CAUTION]
    >
    > 解压目录可能存在同名嵌套的问题，只需要复制内层目录即可。

3. 将 AzCopy 加入[用户环境变量](windows.md#用户变量)

4. 重开终端验证

    ```bash
    azcopy -v
    ```

# 下载 GitHub Actions 构建产物

1. GitHub Actions 已生成构建产物

2. 先使用迅雷点击下载，获取真实下载链接，然后取消迅雷下载

    <img src="assets/image-20261211014906933.png" alt="image-20261211014906933" style="zoom:50%;" />

    <img src="assets/image-20261211015001743.png" alt="image-20261211015001743" style="zoom:50%;" />

    ```
    https://productionresultssa0.blob.core.windows.net/actions-results/08d84324-eca3-86ae-9536-65319c8b5e14/workflow-job-run-c4d70af0-f212-5200-895f-74f88677d7ce/artifacts/d3dfda0b9eb8548d58db546e8d9872f3eae109038b1af47ac0145d79d7a283d2?rscd=attachment%3B+filename%3D%22macOS_Tahoe_26.7.3.iso%22&rsct=application%2Foctet-stream&se=2026-12-10T17%3A58%3A29Z&sig=r3zFpi5wtGmC5d4PJOMEpPNJ2UXEqK27oUTv1hngjNA%3D&ske=2026-12-10T20%3A34%3A33Z&skoid=ca7593d4-ee42-46cd-af88-8b886a2f84eb&sks=b&skt=2026-12-10T16%3A34%3A33Z&sktid=398a6654-997b-47e9-b12b-9515b896b4de&skv=2025-11-05&sp=r&spr=https&sr=b&st=2026-12-10T17%3A48%3A24Z&sv=2025-11-05
    ```

3. 在终端中执行以下命令

    ```bash
    azcopy copy "<下载链接>" "<存储路径和文件名>"
    ```

    ```bash
    azcopy copy "https://productionresultssa0.blob.core.windows.net/actions-results/08d84324-eca3-86ae-9536-65319c8b5e14/workflow-job-run-c4d70af0-f212-5200-895f-74f88677d7ce/artifacts/d3dfda0b9eb8548d58db546e8d9872f3eae109038b1af47ac0145d79d7a283d2?rscd=attachment%3B+filename%3D%22macOS_Tahoe_26.7.3.iso%22&rsct=application%2Foctet-stream&se=2026-12-10T17%3A58%3A29Z&sig=r3zFpi5wtGmC5d4PJOMEpPNJ2UXEqK27oUTv1hngjNA%3D&ske=2026-12-10T20%3A34%3A33Z&skoid=ca7593d4-ee42-46cd-af88-8b886a2f84eb&sks=b&skt=2026-12-10T16%3A34%3A33Z&sktid=398a6654-997b-47e9-b12b-9515b896b4de&skv=2025-11-05&sp=r&spr=https&sr=b&st=2026-12-10T17%3A48%3A24Z&sv=2025-11-05" "D:\tahoe\macOS_Tahoe_26.7.3.iso"
    ```

    **注意**：

    1. 关闭网络代理，否则会通过网络代理下载，耗费代理额度。
    2. 虽然 [macos-iso-builder](macos-iso-builder.md) 的构建产物默认名称为 `macOS_Tahoe_26.7.3.iso.zip`，但此处的文件名还是应该写 `macOS_Tahoe_26.7.3.iso`。

4. 下载时有进度条，速度很快，约5分钟即可下载 18G。



---

临时排查命令

```
azcopy copy "https://productionresultssa0.blob.core.windows.net/actions-results/08d84324-eca3-86ae-9536-65319c8b5e14/workflow-job-run-c4d70af0-f212-5200-895f-74f88677d7ce/artifacts/d3dfda0b9eb8548d58db546e8d9872f3eae109038b1af47ac0145d79d7a283d2?rscd=attachment%3B+filename%3D%22macOS_Tahoe_26.7.3.iso%22&rsct=application%2Foctet-stream&se=2026-12-10T18%3A34%3A30Z&sig=bVQkAYcT8a10MRmyf9m4dOCDq8lBu0HjDuDSuGnvIa8%3D&ske=2026-12-10T20%3A33%3A26Z&skoid=ca7593d4-ee42-46cd-af88-8b886a2f84eb&sks=b&skt=2026-12-10T16%3A33%3A26Z&sktid=398a6654-997b-47e9-b12b-9515b896b4de&skv=2025-11-05&sp=r&spr=https&sr=b&st=2026-12-10T18%3A24%3A25Z&sv=2025-11-05" "D:\tahoe\macOS_Tahoe_26.7.3.iso.zip"
```

```
head -c 4 "macOS_Tahoe_26.7.3.iso.zip" | xxd
```

```
file "macOS_Tahoe_26.7.3.iso"

grep -obUaP "PK" "macOS_Tahoe_26.7.3.iso"
```

