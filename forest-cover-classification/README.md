# Forest Cover Type Classification: Multi-Model Benchmark on UCI Covtype Dataset

## Overview
This project performs a comprehensive benchmark of classical and ensemble machine learning classifiers on the UCI Forest Cover Type dataset (581K samples, 54 features, 7 classes). Models evaluated include Decision Tree (with pre- and post-pruning via cost-complexity), Random Forest, Neural Network (MLP), and Naive Bayes. Grid search and cross-validation are used for hyperparameter tuning, and the best Decision Tree configuration achieves **~91.2% accuracy** on 118K test samples.

## Key Skills Demonstrated
- Large-scale tabular data preprocessing: IQR-based outlier removal, feature scaling
- Decision tree optimization: grid search over depth/splits/leaves, pre-pruning and post-pruning (cost-complexity α)
- Random forest tuning and feature importance analysis
- Neural network training (MLP) with learning curve and loss diagnostics
- Naive Bayes classification
- Multi-class evaluation: accuracy, precision, recall, F1 (per class and weighted)
- Visualization: violin plots, correlation heatmaps, cover type distribution, pruning curve

## Methods & Tools
- **Language**: Python
- **Libraries**: `scikit-learn`, `pandas`, `NumPy`, `matplotlib`, `seaborn`
- **Techniques**: Decision Tree (GridSearchCV, pre/post pruning, `ccp_alpha`), Random Forest, MLPClassifier, GaussianNB, StandardScaler, IQR outlier filter, parallel training with `joblib`

## Dataset
**UCI Forest Cover Type** — 581,012 samples of 30m×30m forest patches in the Roosevelt National Forest (Colorado). 54 features: 10 quantitative (elevation, aspect, slope, hydrology distances, hillshade, road/fire distances) + 4 wilderness area one-hot + 40 soil type one-hot. 7 cover type classes. After IQR filtering: ~472,673 samples used.

## Results
| Model | Test Accuracy |
|---|---|
| Decision Tree (baseline, max_depth=20) | 91.1% |
| Decision Tree (pre-pruning) | 91.2% |
| Decision Tree (post-pruning, best α) | **91.2%** |
| Random Forest | See `RF.ipynb` |
| Neural Network | See `neutral_network.ipynb` |

- Elevation was identified as the most important feature in tree-based models
- Post-pruning with cost-complexity path yields marginal improvement over pre-pruning

## File Structure
```
期末/
├── EDA&decisionTree.ipynb     # EDA + full decision tree analysis (grid search, pre/post pruning)
├── RF.ipynb                   # Random forest implementation and evaluation
├── neutral_network.ipynb      # Final MLP neural network (cleaned version)
├── naive_bayes.ipynb          # Naive Bayes classifier
├── DecisionTreeClassifier.ipynb   # Decision tree experiments
├── grid_search_results.csv    # Grid search results
├── covtype.data.gz            # Raw dataset (compressed)
├── covtype.info               # Dataset documentation
└── final image/               # Final report figures
```

## How to Run
1. Install dependencies: `pip install scikit-learn pandas numpy matplotlib seaborn`
2. Open notebooks in Jupyter and run cells in order.
3. `EDA&decisionTree.ipynb` contains the complete Decision Tree pipeline.
4. `RF.ipynb` contains the Random Forest analysis.

---

# 森林覆盖类型分类：多模型基准对比实验（UCI Covtype 数据集）

## 项目简介
本项目在 UCI 森林覆盖类型数据集（58.1 万样本、54 个特征、7 种类别）上，对多种经典与集成机器学习分类器进行全面基准测试，包括决策树（预剪枝与后剪枝）、随机森林、神经网络（MLP）和朴素贝叶斯。采用网格搜索和交叉验证进行超参数调优，最优决策树在 11.8 万测试样本上准确率达 **约 91.2%**。

## 使用技术
- **语言**：Python
- **主要库**：`scikit-learn`、`pandas`、`NumPy`、`matplotlib`、`seaborn`
- **核心方法**：决策树（GridSearchCV 调参、预剪枝/代价复杂度后剪枝）、随机森林、MLPClassifier、高斯朴素贝叶斯、IQR 异常值过滤、标准化缩放、joblib 并行训练

## 数据集
**UCI 森林覆盖类型数据集** — 科罗拉多州罗斯福国家森林中 58.1 万个 30m×30m 地块的地形与土壤特征。54 个特征（10 个定量特征 + 4 个荒野区域独热编码 + 40 种土壤类型独热编码），7 种目标类别。经 IQR 过滤后保留约 47.3 万个样本。

## 主要结果
| 模型 | 测试准确率 |
|---|---|
| 决策树（基线，max_depth=20） | 91.1% |
| 决策树（预剪枝） | 91.2% |
| 决策树（后剪枝，最优 α） | **91.2%** |

- 海拔（Elevation）在基于树的模型中被识别为最重要的特征
- 代价复杂度后剪枝相比预剪枝有小幅提升

## 文件说明
- `EDA&decisionTree.ipynb`：EDA + 完整决策树分析（网格搜索、预剪枝/后剪枝）
- `RF.ipynb`：随机森林实现与评估
- `neutral_network.ipynb`：MLP 神经网络（最终版本）
- `naive_bayes.ipynb`：朴素贝叶斯分类器
- `grid_search_results.csv`：网格搜索结果
- `covtype.data.gz`：原始数据集（压缩格式）

## 运行方法
1. 安装依赖：`pip install scikit-learn pandas numpy matplotlib seaborn`
2. 在 Jupyter 中打开各 notebook，按顺序运行
3. `EDA&decisionTree.ipynb` 包含完整的决策树分析流程
