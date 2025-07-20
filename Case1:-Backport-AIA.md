# AIA Backport Notes

针对从主线backport的补丁，其最终目的为合入至[rvck/kernel/rvck-6.6](https://github.com/RVCK-Project/rvck/tree/rvck-6.6/)。站在backport任务的视角，则只需要保证补丁能够在rvck下功能正常即可，后续的补丁维护以及提交任务由oerv内核组接管。在考虑对RISC-V同架构下设备的兼容性同时，还需要确保不会破坏其它受支持的架构（arm64/x86等）。

## 涉及到的仓库

- mainline linux: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
- rvck kernel: git@github.com:RVCK-Project/rvck.git- 一个位于github上的个人仓，用于发起PR

建议本地只开一个仓库，将上游仓库以remote形式加进来，方便利用git进行管理。（因为上游提交的backport无需进行patch格式检查）

## 操作流程

由于[rvck/rvck-6.6](https://github.com/RVCK-Project/rvck/tree/rvck-6.6)下可能会存在不稳定且难以合入rvck-6.6的设备支持补丁，在一定程度上会对干扰新补丁的开发。因此在针对AIA特性的backport时，整体上我采取的流程为：

1. 从mainline linux检索AIA以及相关的提交记录
   - 涉及的相关关键字包含`aia`, `imsic`, `aplic`, `riscv-intc`
   - 使用`git log --grep 'xxx' -i --grep 'xxx' -i ...`按commit顺序筛选出所有关联提交
   - 阅读commit message，主观判断提交的相关性，分类为：重要、可选
   - 记录下bugfix提交的关联commit
   - 使用`git log --grep xxxxhash`查询rvck kernel，确认该commit是否已经被引入
   - 对每一个commit进行检视，直到到达主线v6.6的tag之前
2. 从rvck kernel创建新的开发分支
3. 按照主线commit顺序，由老至新逐次cherry-pick所有的重要commit
   - 若该commit具有更新的bugfix commit，则将bugfix提前至直接衔接在该commit后，将二者视为同一次需要测试的改动（但不能squash掉commit本身）
   - 对每一个commit都进行编译验证
     - 有可能该改动并没有被启用并编译，不必专门去启用它
     - 若因为代码依赖关系导致编译失败
       - 使用git blame确定被依赖的头文件/kconfig/Makefile缺少哪些改动，定位相关的commit hash并在本commit之前先引入依赖的commit
       - 对依赖的commit先进行编译验证，递归检查
       - 如果commit隶属于一个series，在合理的范围内尽可能将整个series都引入进来
   - 对每个commit都进行qemu验证
     - 目标特性未完全引入之前，验证的目的是确保不break已有特性，因此验证采用不启用新feature的配置进行
     - 目标特性完全引入之后，则需要进行双份的验证，确保启用或不启用新feature都不会产生问题。
4. 完成rvck kernel的backport工作后，再将补丁迁移至rvck
   - rvck/rvck-6.6是一个不稳定的补丁分支，更新方法是force push，因此需要在开始之前fetch并重新checkout一份
   - 在最新的rvck上创建分支，并cherry-pick前一步的commit成果
     - 理想情况是毫无冲突就完成pick。实际可能出现重复的commit，git能够自动处理。最坏的情况是出现无法自动解开的冲突，此时就需要手工解冲突。
     - 保持自己的backport位于HEAD处，并进行测试。后续的顺序调整由kernel组负责
   - 进行一轮尽可能全面的测试，涵盖qemu、rvck已支持的开发板（如果条件允许）、其它架构
5. 再基于rvck创建一个新分支，用于修改commit message并发起最终的PR
6. 等待kernel组的反馈，并按需修改

## 分支管理

总共创建三个本地分支：两个不同阶段的开发分支，与一个track到远程用于发PR的分支。PR分支采用force push方式进行。建议保留上述分支，以供后续问题定界定位，并按需产出新版本。

## commit msg格式

### OLK要求的commit message样例

```
genirq/irqdomain: Remove the param count restriction from select()

mainline inclusion
commit de1ff306dcf4546d6a8863b1f956335e0d3fbb9b
category: cleanup
bugzilla: https://github.com/RVCK-Project/rvck/issues/1

--------------------------------

Now that the GIC-v3 callback can handle invocation with a fwspec parameter
count of 0 lift the restriction in the core code and invoke select()
unconditionally when the domain provides it.

Preparatory change for per device MSI domains.

Signed-off-by: Thomas Gleixner <tglx@linutronix.de>
Signed-off-by: Anup Patel <apatel@ventanamicro.com>
Signed-off-by: Thomas Gleixner <tglx@linutronix.de>
Link: https://lore.kernel.org/r/20240127161753.114685-3-apatel@ventanamicro.com
Signed-off-by: Hangfan Li <lihangfan@iscas.ac.cn>
```

### 拆分分析

上游提交的原始first line:

```
genirq/irqdomain: Remove the param count restriction from select()
mainline inclusion
```

rvck kernel的meta：

```
commit de1ff306dcf4546d6a8863b1f956335e0d3fbb9b
category: cleanup
bugzilla: https://github.com/RVCK-Project/rvck/issues/1

--------------------------------
```

上游提交的剩余message body与sob：

```
Now that the GIC-v3 callback can handle invocation with a fwspec parameter
count of 0 lift the restriction in the core code and invoke select()
unconditionally when the domain provides it.

Preparatory change for per device MSI domains.

Signed-off-by: Thomas Gleixner <tglx@linutronix.de>
Signed-off-by: Anup Patel <apatel@ventanamicro.com>
Signed-off-by: Thomas Gleixner <tglx@linutronix.de>
Link: https://lore.kernel.org/r/20240127161753.114685-3-apatel@ventanamicro.com
```

自己的sob

```
Signed-off-by: Hangfan Li <lihangfan@iscas.ac.cn>
```

### OLK的meta信息

参考：https://gitee.com/openeuler/community/blob/master/sig/Kernel/%E8%A1%A5%E4%B8%81%E6%8F%90%E4%BA%A4%E8%A7%84%E8%8C%83.md#2-%E8%A1%A5%E4%B8%81%E6%A0%BC%E5%BC%8F%E5%AE%9A%E4%B9%89

### 关注点

- 自己的sob与上游的sob不空行
- bugzilla填写到关联的rvck的issue

