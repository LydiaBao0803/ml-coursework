# LinkedIn Job Market Analysis: Geospatial Distribution and Salary Insights

## Overview
This project analyzes a LinkedIn jobs dataset (~33,000 U.S. job listings) to uncover geographic distribution patterns, salary structures, experience-level trends, and employer characteristics. The analysis combines EDA with geospatial choropleth mapping (GeoPandas + shapefile) to visualize job concentration by U.S. state, alongside correlation analysis of key numeric features (salary, views, employee/follower counts).

## Key Skills Demonstrated
- Large-scale job market data analysis with pandas (33K+ records, 24 variables)
- Geospatial data visualization using GeoPandas and US state shapefiles
- Choropleth mapping of job distribution across U.S. states
- Categorical variable analysis: work type, experience level, pay period, application type
- Feature type handling: mixed categorical, boolean, and continuous variables
- Correlation heatmap and multi-variable EDA

## Methods & Tools
- **Language**: Python
- **Libraries**: `pandas`, `NumPy`, `geopandas`, `matplotlib`, `seaborn`
- **Data**: LinkedIn Jobs ML Dataset (33,246 listings)
- **Techniques**: Data cleaning (missing value handling, dtype casting), geospatial merge on U.S. state shapefile, choropleth map, correlation matrix, count plots, frequency distribution

## Dataset
**LinkedIn Jobs ML Dataset** — 33,246 U.S. job postings with 24 variables including company name, follower/employee count, job title, job description, min/max/median salary, pay period, work type (remote/in-person/hybrid), location, state code, experience level, sponsored status, and application type. A data dictionary (`LinkedInJobs_MLDataset Data Dictionary.txt`) is included.

## Results
- California (CA), Texas (TX), and New York (NY) show the highest job posting concentrations
- A majority of listings (~85%) are from companies with a LinkedIn page; ~14.5% are remote
- Only ~40% of listings include salary information; among those, high variance in compensation range
- Experience level distribution: mix of entry level, mid-senior, and unlisted
- Choropleth map highlights coastal concentration of job opportunities

## File Structure
```
final project/
├── discovery.ipynb                              # Main EDA + geospatial visualization
├── changefile.ipynb                             # Data preprocessing utilities
├── america.shp / .dbf / .shx / .prj / .cpg     # U.S. state-level shapefile
├── LinkedInJobs_MLDataset Data Dictionary.txt   # Feature descriptions
├── job_dist.png                                 # Job distribution map
├── constant_variables.png                       # Feature analysis output
└── problem.docx                                 # Project problem statement
```

> **Note**: The raw `LinkedInJobs.csv` dataset is not included in this repository due to file size. Download it from Kaggle: [LinkedIn Job Postings](https://www.kaggle.com/datasets/arshkon/linkedin-job-postings).

## How to Run
1. Install dependencies: `pip install pandas numpy geopandas matplotlib seaborn`
2. Download `LinkedInJobs.csv` and place it in this directory.
3. Open `discovery.ipynb` and run all cells.

---

# LinkedIn 招聘数据分析：地理分布与薪资洞察

## 项目简介
本项目对约 3.3 万条美国 LinkedIn 职位数据进行分析，揭示地理分布规律、薪资结构、经验等级趋势和雇主特征。通过 GeoPandas 结合美国州级 shapefile 绘制职位分布热力图，结合多变量探索性分析（EDA），直观呈现各州招聘机会的集中程度及关键特征的相关关系。

## 使用技术
- **语言**：Python
- **主要库**：`pandas`、`NumPy`、`geopandas`、`matplotlib`、`seaborn`
- **核心方法**：大规模职位数据清洗与类型处理、地理空间合并与 Choropleth 热力图、相关矩阵、分类变量频率分析

## 数据集
**LinkedIn Jobs ML 数据集** — 33,246 条美国职位发布记录，24 个变量，包括公司名称、关注者/员工数、职位名称、描述、最小/最大/中位薪资、薪资周期、工作方式（远程/现场/混合）、位置、州代码、经验等级、是否赞助、申请类型等。

## 主要结果
- 加利福尼亚州（CA）、德克萨斯州（TX）、纽约州（NY）职位发布数量最多
- 约 85% 的职位来自有 LinkedIn 主页的公司；约 14.5% 为远程职位
- 仅约 40% 的职位注明薪资信息，薪酬范围差异悬殊
- 热力图清晰展示美国东西海岸的职位高度集中特征

## 文件说明
- `discovery.ipynb`：主要 EDA 与地理空间可视化分析
- `changefile.ipynb`：数据预处理工具
- `america.shp` 等：美国州级 shapefile 地理数据
- `LinkedInJobs_MLDataset Data Dictionary.txt`：字段说明文档
- `job_dist.png`：职位分布地图输出

## 运行方法
1. 安装依赖：`pip install pandas numpy geopandas matplotlib seaborn`
2. 从 Kaggle 下载 `LinkedInJobs.csv` 并放入本目录
3. 打开 `discovery.ipynb` 并运行所有单元格
