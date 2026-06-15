# Задание 14 — трёхмерная реконструкция сцены (COLMAP)

Полный цикл фотограмметрии: по набору фотографий восстанавливаются позы камер и геометрия
сцены, результат сохраняется в формате PLY.

**Объект:** фасад замка Со (*Château de Sceaux*, Франция), 11 кадров по дуге.
Использован открытый набор `ImageDataset_SceauxCastle` (P. Moulon).

## Что сделано

1. **SfM (Structure-from-Motion)** — извлечение SIFT-признаков, полный (exhaustive) мэтчинг
   всех 55 пар кадров, инкрементальная реконструкция с глобальным **Bundle Adjustment**.
2. **Экспорт** разреженного облака и позиций камер в PLY.
3. **MVS-альтернатива** — реконструкция поверхности в Open3D (оценка нормалей + Poisson).
   Полноценный `patch_match_stereo` не применялся: он работает только на CUDA, которой нет
   на Apple Silicon, поэтому плотный этап заменён программной триангуляцией.

Весь SfM запускается прямо из ноутбука через `pycolmap` на CPU, без GUI и без сборки бинарника.

## Результаты

| Метрика | Значение |
|---------|----------|
| Зарегистрировано камер | 11 / 11 |
| Точек 3D | ~7900 |
| Mean reprojection error | < 1 px |

### Исходный кадр
![sample](results/sample.jpg)

### Облако точек + позы камер
![reconstruction](results/reconstruction_views.png)

### Разреженное облако
![cloud](results/cloud_plotly.png)

### Реконструкция поверхности (Poisson)
![mesh](results/mesh_plotly.png)

## Файлы

```
task-14-3d/
├── task_14_3d_reconstruction.ipynb   # ноутбук со всем пайплайном
├── images/                           # 11 исходных кадров + калибровка K.txt
├── results/
│   ├── sparse_cloud.ply              # разреженное облако (SfM)
│   ├── mesh.ply                      # полигональная сетка (Poisson)
│   ├── reconstruction_views.png      # облако + позы камер
│   ├── cloud_plotly.png              # облако крупным планом
│   ├── mesh_plotly.png               # рендер поверхности
│   └── sample.jpg                    # образец исходного кадра
├── requirements.txt
└── README.md
```

## Запуск

```bash
pip install -r requirements.txt
jupyter notebook task_14_3d_reconstruction.ipynb
```

Ноутбук читает кадры из `images/`, считает SfM (около минуты на извлечение признаков)
и складывает все результаты в `results/`.

## Замечания по платформе

- На Apple Silicon (ARM64) CUDA недоступна — SIFT и мэтчинг считаются на CPU.
- Визуализация сделана на Plotly с offscreen-рендером в PNG; `draw_geometries` из Open3D
  на больших облаках на этой машине ведёт себя нестабильно.
- Качество поверхности ограничено отсутствием настоящего MVS, но разреженная модель и
  построенная по ней сетка корректно передают форму фасада.

## Источник данных

`ImageDataset_SceauxCastle` — фотографии «Chateau de Sceaux», © 2012 Pierre Moulon.
