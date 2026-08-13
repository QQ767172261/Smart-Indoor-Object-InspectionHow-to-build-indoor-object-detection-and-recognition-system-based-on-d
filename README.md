智慧室内物品巡检-室内物品数据集(v5/v8模型)/YOLO室内物品检测」
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ad60db85abcc4414bfe0fb16741a118c.png)


【说明】
图片数量4315张，已标注txt格式
训练集验证集按3452:863划分，可直接用于目标检测训练
有yolov5-v7.0训练好的模型结果(训练100轮、预训练模型yolov5s.pt、mAP0.879)
有yolov8训练好的模型结果(训练100轮、预训练模型yolov8n.pt、mAP0.870)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ae6250e6048e407480f1ff5839c18726.png)

【类别】
0: TV（电视机）
1: bed（床）
2: chair（椅子）
3: clock（时钟）
4: console（电视柜）
5: door（门）
6: fan（风扇）
7: light（灯具）
8: sofa（沙发）
9: table（桌子）
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/3e363bf0a9cd4169abab6b7524d2470b.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/a5eda9c48f19407a9e90ff03ec24687c.png)
# 室内物品数据集｜YOLOv5 + YOLOv8 双模型训练完成｜4315 张标注好直接训练
## 一、数据集信息表格
| 项目 | 详细内容 |
| :--- | :--- |
| 数据集名称 | 室内物品检测数据集 |
| 总数量 | **4315 张** |
| 训练集 : 验证集 | **3452 : 863**（已划分好） |
| 标注格式 | **TXT（YOLO格式）** |
| 类别数量 | **10 类** |
| 适配模型 | YOLOv5、YOLOv7、YOLOv8 直接训练 |
| 训练状态 | 提供**训练好的权重 + 训练结果** |

---

## 二、10 类标准中文对照表
```
0: 电视机 (TV)
1: 床 (bed)
2: 椅子 (chair)
3: 时钟 (clock)
4: 电视柜 (console)
5: 门 (door)
6: 风扇 (fan)
7: 灯具 (light)
8: 沙发 (sofa)
9: 桌子 (table)
```

---

## 三、模型训练结果（开箱即用）
### ✅ YOLOv5 训练结果
- 模型：`yolov5s.pt`
- 轮数：100 轮
- mAP@0.5：**0.879**
- 提供：`best.pt`、训练日志、结果图

### ✅ YOLOv8 训练结果
- 模型：`yolov8n.pt`
- 轮数：100 轮
- mAP@0.5：**0.870**
- 提供：`best.pt`、训练日志、结果图

---

## 四、数据集目录结构（已整理好）
```
indoors/
├── images/
│   ├── train/  # 3452 张
│   └── val/    # 863 张
├── labels/
│   ├── train/
│   └── val/
├── indoors.yaml  # 配置文件
├── yolov5/       # v5训练代码+权重
└── yolov8/       # v8训练代码+权重
```

---

## 五、YOLO 配置文件 `indoors.yaml`
```yaml
train: ./images/train
val: ./images/val

nc: 10
names:
  0: TV
  1: bed
  2: chair
  3: clock
  4: console
  5: door
  6: fan
  7: light
  8: sofa
  9: table
```

---

## 六、YOLOv8 训练代码（直接运行）
```python
from ultralytics import YOLO

model = YOLO('yolov8n.pt')
model.train(
    data='indoors.yaml',
    epochs=100,
    batch=16,
    imgsz=640,
    patience=10,
    device=0
)
```

---

## 七、推理测试代码
```python
from ultralytics import YOLO
import cv2

model = YOLO('best.pt')
img = cv2.imread('test.jpg')
results = model(img)
cv2.imwrite('result.jpg', results[0].plot())
```

---

## 八、数据集亮点
✅ **4315 张高质量室内场景图片**
✅ **10 类常见物品全覆盖**
✅ **标注 TXT 格式，直接训练无需转换**
✅ **训练集验证集已自动划分 3452:863**
✅ **提供 YOLOv5 / YOLOv8 训练好的模型**
✅ **mAP 高达 0.87+，工业可用级别**

---

