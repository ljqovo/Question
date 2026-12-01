我重新检查了你上传的六份网表，发现一个需要纠正的重要细节：**这不只是&#x20;**`pstxprt.dat`**&#x20;中的文字不同，**`pstchip.dat`**&#x20;中对应的 primitive 名称也发生了变化。**

以 C456 为例：

| 项目                        | 你的网表         | 别人的网表                        |
| ------------------------- | ------------ | ---------------------------- |
| 器件位号                      | C456         | C456                         |
| `pstxprt` 中的 PART_NAME    | `4_7UF_0402` | `CAP_NP_C0402_4.7UF_C0402-8` |
| `pstchip` 中的 primitive 名称 | `4_7UF_0402` | `CAP_NP_C0402_4.7UF_C0402-8` |
| 引脚编号                      | 1、2          | 1、2                          |
| JEDEC_TYPE                | C0402        | C0402                        |
| VALUE                     | 4.7UF        | 4.7UF                        |

这说明两份网表对同一个器件使用了不同的器件类型标识，但目前看到的引脚编号和封装类型信息相同。

因此，不能仅凭 2,360 Bytes 的差异判断电路连接错误，但也不能把它简单当作无关紧要的文字变化。

我已经基本确定原因了：**你的网表和别人的网表，使用了不同的器件类型命名规则。很可能是你这边的旧式&#x20;**`DEVICE`**&#x20;属性正在生效，而别人没有使用这个属性。**

而且有一种方法，可以在不修改原理图和器件库的情况下消除这个差异。

## **一、这个差异会影响什么？**

先区分三个概念：

| 字段           | 含义          | C456 示例      |
| ------------ | ----------- | ------------ |
| 外层 PART_NAME | 器件类型标识      | `4_7UF_0402` |
| 内层 PART_NAME | 原理图源器件名称    | `CAP_NP`     |
| JEDEC_TYPE   | 实际 PCB 封装名称 | `C0402`      |

Cadence 16.6 用户手册说明，外层 Part Name 可以由 Source Package、PCB Footprint 和配置文件中的 ComponentDefinitionProps 属性组合生成。`JEDEC_TYPE` 才是实际 PCB Footprint 属性。

[image](https://www.google.com/s2/favicons?domain=https://www.i-t.com\&sz=32)

i-t.com+1



所以：

**1. 对电气连接没有影响**

你和别人的 `pstxnet.dat` 除了生成时间，其他内容完全一致。

**2. 对实际封装的影响**

我检查了13组不同名称对应的器件：

- 引脚编号一致。
- `PART_NAME` 一致。
- `JEDEC_TYPE` 一致。
- `VALUE` 一致。
- `ALT_SYMBOLS` 一致（有该属性的器件）。

例如 C456，两边都是 C0402 封装，引脚都是1、2。

因此，目前没有证据表明实际封装发生了变化。

**3. 对 PCB Editor 的影响**

这个差异仍然值得消除。

因为外层 PART_NAME 是物理器件类型标识。如果原有 PCB 工程使用另一套器件类型名称，进行 Netrev 或 ECO 更新时，可能出现器件类型匹配差异，甚至被识别为不同的器件定义。

因此，我建议在正式导入 PCB 之前统一命名规则。

## **二、为什么会出现这个差异？**

我认为最可能的原因是旧式 `DEVICE` 属性。

Cadence 对这个属性有专门说明：

- 如果器件存在 `DEVICE` 属性，网表可以直接使用该属性值作为器件类型名称。
- 如果不使用 `DEVICE` 属性，则根据 Source Package、PCB Footprint 和配置文件中的属性自动组合名称。

  [image](https://www.google.com/s2/favicons?domain=https://www.manualzz.com\&sz=32)

  Manualzz+1



这正好解释了你的两种命名。

**你的网表：使用 DEVICE 名称**

```
4_7UF_0402
0_1UF_0402
39_2_0402
```

**别人的网表：自动组合名称**

```
CAP_NP_C0402_4.7UF_C0402-8
CAP_NP_C0402_0.1UF_C0402-8
RES_R0402_39.2R
```

我检查到：

- 共有188个器件记录存在差异。
- 涉及13种器件类型。
- 电容123个，电阻65个。
- 累计名称长度差异恰好是2360 Bytes。

这就是你看到的883 KB和885 KB差异的直接原因。

另外，两边使用的 C456 原理图层次路径相同，因此不能简单归因于器件位号或者网络连接变化。

## **三、怎么消除差异？（推荐方案）**

不修改原理图和器件库

OrCAD 16.6 提供了一个专门的环境变量：

```
IGNORE_PROP=DEVICE
```

它的作用是让 Capture 在 PCB Editor 网表生成流程中忽略旧式 DEVICE 属性，不需要删除器件库中的 DEVICE 属性。

这是 Cadence 16.6 用户手册明确介绍的处理方式。

[image](https://www.google.com/s2/favicons?domain=https://www.i-t.com\&sz=32)

i-t.com



### **第一步：打开 Windows 环境变量设置**

1. 关闭 OrCAD Capture。
2. 点击 Windows 开始菜单。
3. 搜索：

`编辑系统环境变量`

4\. 打开后点击「环境变量」。

[How to Fix the “Windows Cannot Find windir System32 exe” Error on Windows 11](https://images.openai.com/static-rsc-4/uzSXOKRiUyTmXOvotJ-t3heK2Asva3ZIy1Pe0dePl41f3vi4xp5Nc1cDi-tiu-3v2DM4N8etJM-r1K21vfjQMDWkwgqsSuannQasFVfJkMLjdsJ887Fq4SCUQ2bFqytyRqtJHOSuVX42PPYbQaIuLRWMLh4gwPbeUQhIuh_uiXY?purpose=inline)

[allthings.how](https://allthings.how/how-to-fix-the-windows-cannot-find-windir-system32-exe-error-on-windows-11/?utm_source=chatgpt.com)

### **第二步：新建环境变量**

在「用户变量」区域点击新建。

填写：

变量名

IGNORE_PROP

&#x20;复制

变量值

DEVICE

&#x20;复制

点击确定，保存环境变量。

如果当前用户变量设置后没有生效，再按照手册说明，由管理员设置为系统环境变量。系统变量需要管理员权限。

### **第三步：重新打开 OrCAD**

注意：必须完全关闭 Capture，再重新打开。

因为 Capture 需要重新读取环境变量。

### **第四步：重新生成网表**

回到：

`Tools → Create Netlist → PCB Editor`

保持原来的设置：

| 设置项                            | 设置              |
| ------------------------------ | --------------- |
| Configuration File             | 原来的 allegro.cfg |
| Combined property string       | PCB Footprint   |
| Device/Net/Pin Name Char Limit | 暂时保持31          |
| 输出目录                           | 新建 ALLEGRO_TEST |

点击 OK，重新生成网表。

### **第五步：检查结果**

重点检查下面三个器件：

| 器件   | 预期生成名称                       |
| ---- | ---------------------------- |
| C456 | `CAP_NP_C0402_4.7UF_C0402-8` |
| C459 | `CAP_NP_C0402_0.1UF_C0402-8` |
| R202 | `RES_R0402_39.2R`            |

如果出现这些名称，说明 DEVICE 属性已经被忽略，命名方式与另一份网表统一了。

## **四、还有一个问题需要注意**

你的网表生成日志里还有：

```
-l 31
```

这表示当前名称长度限制为31个字符。

日志中的 `ORCAP-36006` 警告就是部分长名称被截断造成的。

这和目前188个器件的命名差异是两个独立问题。

如果你希望保留所有长器件名称，可以考虑将 Device/Net/Pin Name Char Limit 设置为255，但必须与你对照的工程使用相同设置。Cadence 社区也给出了255的设置建议。

[image](https://www.google.com/s2/favicons?domain=https://community.cadence.com\&sz=32)

Cadence Community



**不要为了消除这次2 KB差异，直接修改这个31的设置。**

## **五、我建议你现在先做一件事**

先不要改动任何 `.dsn`、`.olb` 或 `allegro.cfg` 文件。

先设置：

```
IGNORE_PROP=DEVICE
```

然后重新生成到 `ALLEGRO_TEST` 文件夹。

把新生成的 `pstxprt.dat` 和 `pstchip.dat` 发给我。

我会再次逐项比较，确认：

1. 188个器件名称是否全部统一。
2. 两份 `pstxprt.dat` 是否除了生成时间外完全一致。
3. 两份 `pstchip.dat` 是否也实现一致。
4. 是否还有其他名称被自动修改。

这样我们就能在不修改原始原理图和器件库的前提下，把这次网表差异彻底查清楚。
