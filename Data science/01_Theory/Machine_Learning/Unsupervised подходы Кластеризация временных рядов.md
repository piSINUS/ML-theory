# {{Unsupervised подходы Кластеризация временных рядов}}  
> Категория:: [[Machine_Learning]]
> Тема:: [[Обучение с учителем]]
> Дата:: {{04.09.2025}}

### 1. **Кластеризация на основе признаков (Feature-based)**

**Идея:** Извлекаем статистические признаки из каждого временного ряда и кластеризуем по этим признакам.
```python
import numpy as np
import pandas as pd
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler
import matplotlib.pyplot as plt

def extract_features(series):
    """Извлечение признаков из временного ряда"""
    features = {
        'mean': np.mean(series),
        'std': np.std(series),
        'variance': np.var(series),
        'skewness': pd.Series(series).skew(),
        'kurtosis': pd.Series(series).kurtosis(),
        'rms': np.sqrt(np.mean(np.square(series))),
        'max': np.max(series),
        'min': np.min(series),
        'range': np.ptp(series)  # peak-to-peak
    }
    return list(features.values())

# Генерация синтетических временных рядов
np.random.seed(42)
n_series = 100
series_length = 50

# Создаем 3 типа временных рядов
series_list = []
for i in range(n_series):
    if i < 33:
        # Тип 1: Синусоида с шумом
        t = np.linspace(0, 4*np.pi, series_length)
        series = np.sin(t) + 0.2 * np.random.normal(size=series_length)
    elif i < 66:
        # Тип 2: Линейный тренд + шум
        series = 0.1 * np.arange(series_length) + 0.3 * np.random.normal(size=series_length)
    else:
        # Тип 3: Квадратичный тренд
        t = np.linspace(-2, 2, series_length)
        series = t**2 + 0.2 * np.random.normal(size=series_length)
    
    series_list.append(series)

# Извлекаем признаки
features = np.array([extract_features(series) for series in series_list])

# Нормализуем и кластеризуем
scaler = StandardScaler()
features_scaled = scaler.fit_transform(features)

kmeans = KMeans(n_clusters=3, random_state=42)
clusters = kmeans.fit_predict(features_scaled)

# Визуализация
plt.figure(figsize=(15, 5))

# Показываем по несколько примеров из каждого кластера
for cluster_id in range(3):
    plt.subplot(1, 3, cluster_id + 1)
    cluster_series = [series_list[i] for i in range(len(series_list)) if clusters[i] == cluster_id]
    
    # Показываем первые 5 рядов из кластера
    for i, series in enumerate(cluster_series[:5]):
        plt.plot(series, alpha=0.7, label=f'Series {i+1}' if i == 0 else "")
    
    plt.title(f'Cluster {cluster_id}')
    plt.xlabel('Time')
    if cluster_id == 0:
        plt.ylabel('Value')
    plt.legend()

plt.tight_layout()
plt.show()
```

```python
# пример кода
```

```python
# пример кода
```

```python
# пример кода
```

```python
# пример кода
```

```python
# пример кода
```
## 🔗 Полезные ссылки
