計算 Exception 數量，並使用 type, operation_Name 排序
```bash
exceptions | summarize Count=count() by outerMessage, type, operation_Name | sort by type , operation_Name, Count
```