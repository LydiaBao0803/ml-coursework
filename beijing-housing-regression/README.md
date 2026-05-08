# Beijing Housing Price Analysis: Linear Regression, PCA, and Causal Inference

## Overview
This project analyzes Beijing residential housing price data to identify the key structural, locational, and policy-related determinants of per-unit housing prices. The analysis applies OLS linear regression, log-transformation for heteroskedasticity correction, Principal Component Analysis (PCA) for dimensionality reduction, and outlier detection using standardized residuals — providing both predictive modeling and exploratory insights into the Beijing real estate market.

## Key Skills Demonstrated
- Linear regression model building and diagnostics (residual plots, QQ plots)
- Log transformation to address non-normality and heteroskedasticity
- PCA from scratch using correlation matrix eigen-decomposition (no sklearn)
- Dimensionality reduction: scree plot analysis and cumulative variance explained
- Outlier detection using 3σ rule on standardized residuals
- Correlation heatmap for multicollinearity analysis
- Factor variable handling: floor type, building type, renovation condition, subway access, district
- R Markdown reproducible reporting

## Methods & Tools
- **Language**: R
- **Libraries**: `dplyr`, `ggplot2`, `GGally`
- **Techniques**: OLS linear regression (`lm`), log-transformed regression, standardized residual analysis, PCA via `eigen()` on correlation matrix, variance proportion and cumulative scree plot, PC regression (PC1–PC3)

## Dataset
**Beijing Second-Hand Housing Prices** — large-scale dataset (`house_price.csv`, ~31MB) containing residential property listings in Beijing with features including: living rooms, drawing rooms, bathrooms, floor type, building type, construction year, renovation condition, building structure, property ownership duration (5-year rule), subway access, and district. Response variable: per-unit price (CNY/m²).

## Results
- Log-transformed OLS significantly improved residual normality vs. raw price regression
- Total price was excluded as a response due to excessive concentration; unit price provides better discriminative power
- First 10 principal components explain a substantial portion of total variance (scree plot in report)
- PC regression on PC1–PC3 demonstrates feasibility of dimensionality reduction for price modeling
- Outlier records (residual < −8 on log scale) identified and analyzed as extreme pricing anomalies
- Subway access and district emerged as influential categorical predictors

## File Structure
```
final project/
├── code.Rmd                  # Main R Markdown analysis (regression + PCA)
├── house_price.csv           # Raw Beijing housing dataset (~31MB)
├── Data Preprocessing.docx   # Data preprocessing documentation
└── final project.Rproj       # RStudio project file
```

## How to Run
1. Open `final project.Rproj` in RStudio.
2. Install dependencies: `install.packages(c("dplyr", "ggplot2", "GGally"))`
3. Open `code.Rmd` and click **Knit** (HTML output).

---

# 北京二手房价格分析：线性回归、主成分分析与因果推断

## 项目简介
本项目对北京二手住宅房价数据进行多维度分析，探究影响每平方米房价的结构性、位置性和政策性因素。分析流程包含 OLS 线性回归、对数变换异方差修正、从头实现的主成分分析（PCA，基于相关矩阵特征分解）以及基于标准化残差的异常值检测，兼顾预测建模与市场洞察。

## 使用技术
- **语言**：R
- **主要库**：`dplyr`、`ggplot2`、`GGally`
- **核心方法**：OLS 线性回归（`lm`）、对数变换回归、标准化残差分析（3σ 原则）、基于 `eigen()` 的 PCA、碎石图与累积方差解释率、PC 回归（PC1–PC3）

## 数据集
**北京二手住宅房价数据集** — 大规模数据（`house_price.csv`，约 31MB），包含北京市住宅物业挂牌信息，特征涵盖客厅数、书房数、卫生间数、楼层类型、建筑类型、建成年份、装修状况、建筑结构、满五年产权、地铁通达性和行政区。响应变量：单价（元/平方米）。

## 主要结果
- 对数变换的 OLS 回归显著改善了残差正态性
- 总价因数据过度集中被排除，单价作为响应变量区分效果更好
- 前 10 个主成分解释了大部分总方差（见碎石图）
- PC1–PC3 的主成分回归验证了降维对房价建模的可行性
- 地铁通达性和行政区被识别为重要的分类预测因子

## 文件说明
- `code.Rmd`：主要分析脚本（回归 + PCA）
- `house_price.csv`：北京房价原始数据（约 31MB）
- `Data Preprocessing.docx`：数据预处理说明文档
- `final project.Rproj`：RStudio 项目文件

## 运行方法
1. 在 RStudio 中打开 `final project.Rproj`
2. 安装依赖：`install.packages(c("dplyr", "ggplot2", "GGally"))`
3. 打开 `code.Rmd`，点击 **Knit** 输出 HTML 报告
