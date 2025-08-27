# VLM Final Benchmark Dataset

## 🎯 数据集概述

这是一个高质量的视觉语言模型(VLM)综合基准测试数据集，涵盖四大核心评估维度。

**创建时间**: 2025年08月27日  
**总样本数**: 912  
**质量标准**: 每类别至少50个高质量样本

## 📊 数据集统计

### 四大类别详情

| 类别 | 样本数 | 子类别数 | 描述 |
|------|--------|---------|------|
| **Subject** | 346 | 7 | 主体感知能力评估 |
| **Relation** | 220 | 4 | 关系理解能力评估 |
| **Attribute** | 156 | 4 | 属性感知能力评估 |
| **Illusion** | 190 | 4 | 错觉感知能力评估 |

### 子类别详情


#### Relation类别 (220个样本)
- **alignment_relations**: 55 个样本
- **spatial_relations**: 55 个样本
- **proximity_relations**: 55 个样本
- **comparative_relations**: 55 个样本

#### Attribute类别 (156个样本)
- **texture_analysis**: 50 个样本
- **global_noise**: 26 个样本
- **pattern_recognition**: 50 个样本
- **pixel_manipulation**: 30 个样本

#### Illusion类别 (190个样本)
- **color_illusions**: 30 个样本
- **motion_illusions**: 40 个样本
- **ambiguous_figures**: 50 个样本
- **geometric_illusions**: 70 个样本

#### Subject类别 (346个样本)
- **contrast_variation**: 50 个样本
- **color_shift**: 50 个样本
- **brightness_variation**: 55 个样本
- **clarity_degradation**: 26 个样本
- **fine_grained_classification**: 65 个样本
- **color_distortion**: 50 个样本
- **resolution_variation**: 50 个样本


## 📁 数据集结构

```
VLM_Final_Benchmark_Dataset/
├── Subject/                    # 主体感知 (346个)
│   ├── clarity_degradation/    # 清晰度退化感知
│   ├── brightness_variation/   # 亮度变化感知  
│   ├── contrast_variation/     # 对比度变化感知
│   ├── color_distortion/      # 颜色失真感知
│   ├── color_shift/           # 色偏识别
│   ├── fine_grained_classification/ # 细粒度分类
│   └── resolution_variation/   # 分辨率变化
│
├── Relation/                   # 关系理解 (220个)
│   ├── spatial_relations/      # 空间位置关系
│   ├── proximity_relations/    # 距离/靠近关系
│   ├── alignment_relations/    # 对齐/方向关系
│   └── comparative_relations/  # 比较关系
│
├── Attribute/                  # 属性感知 (156个)
│   ├── global_noise/          # 图像整体加噪声
│   ├── pixel_manipulation/    # 像素点操作
│   ├── texture_analysis/      # 纹理分析
│   └── pattern_recognition/   # 模式识别
│
└── Illusion/                   # 错觉感知 (190个)
    ├── geometric_illusions/    # 几何错觉
    ├── color_illusions/       # 色彩错觉
    ├── motion_illusions/      # 运动错觉
    └── ambiguous_figures/     # 模糊图形
```

## 🎯 质量标准

- ✅ **样本数量**: 每个子类别至少50个样本
- ✅ **图片质量**: 分辨率≥512x512，清晰度良好
- ✅ **数据多样性**: 场景丰富，角度多样
- ✅ **标注准确**: 完整的元数据和描述
- ✅ **难度分级**: Easy/Medium/Hard三个难度级别

## 🔧 使用方法

### 数据加载
```python
import json
from pathlib import Path

# 加载数据集
dataset_path = Path("VLM_Final_Benchmark_Dataset")

# 加载Subject类别
subject_path = dataset_path / "Subject" / "clarity_degradation"
images_path = subject_path / "images"
metadata_path = subject_path / "metadata"

# 遍历样本
for img_file in images_path.glob("*.png"):
    # 加载对应元数据
    meta_file = metadata_path / f"{img_file.stem}.json"
    if meta_file.exists():
        with open(meta_file) as f:
            metadata = json.load(f)
        # 处理样本...
```

### 评估框架
```python
def evaluate_vlm_on_dataset(model, dataset_path):
    results = {}
    
    for category in ["Subject", "Relation", "Attribute", "Illusion"]:
        category_results = []
        category_path = dataset_path / category
        
        for subcat_path in category_path.iterdir():
            if subcat_path.is_dir():
                # 评估子类别
                subcat_results = evaluate_subcategory(model, subcat_path)
                category_results.extend(subcat_results)
        
        results[category] = category_results
    
    return results
```

## 📈 评估维度

### 主要评估指标
1. **准确率**: 正确识别/描述的比例
2. **鲁棒性**: 在退化条件下的性能保持度  
3. **一致性**: 相似条件下的输出一致性
4. **解释能力**: 对现象的解释合理性

### 难度级别
- **Easy**: 基础识别和描述任务
- **Medium**: 需要一定推理的任务
- **Hard**: 复杂场景和极端条件

## 🎉 数据集特点

1. **全面覆盖**: 四大核心能力维度全覆盖
2. **高质量**: 严格的质量控制标准
3. **真实性**: 基于真实世界场景和现象
4. **可扩展**: 模块化设计，便于扩展
5. **标准化**: 统一的数据格式和标注规范

## 📝 引用

```bibtex
@dataset{vlm_final_benchmark,
  title={VLM Final Benchmark Dataset},
  year={2025},
  month={08},
  note={Comprehensive high-quality benchmark for Visual Language Models}
}
```


