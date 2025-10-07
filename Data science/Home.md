## 📊 Обзор

```dataview
table file.name as "Recent Notes", file.mtime as "Last Modified"
from ""
where file.name != "Home"
sort file.mtime desc
limit 10
```
