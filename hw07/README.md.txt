# HW07 胸部X光肺炎二分类作业
## 一、目录结构
- train.py：完整训练、验证、测试评估代码
- requirements.txt：运行所需环境依赖
- report.md：实验报告
- figures/：训练曲线、混淆矩阵图片

## 二、运行方式
1. 下载数据集 Chest X-Ray Images (Pneumonia)，解压后得到 chest_xray 文件夹
2. 修改 train.py 中 BASE_DIR 为你本地 chest_xray 的路径
3. 安装环境：pip install -r requirements.txt
4. 运行训练：python train.py

## 三、测试集最终指标摘要
- Accuracy: 0.8846
- Precision: 0.8792
- Recall: 0.9421
- F1: 0.9096