# 说明 
DSL是与具体存储相关的语言进行分析或导出。例如，
- 导出MySQL中数据时，使用SQL进行数据过滤。
- 导出ElasticSearch数据时，使用ElasticSearch DSL进行数据过滤。

## 分析 vs 导出

- 分析
  - 将匹配的数据，导出为sqlite文件。可以使用sqlite查询进行数据过虑，二次分析。
- 导出
  - 将匹配的数据，导出为csv文件。

## 数据检索 转为 DSL处理导（分析、导出）



