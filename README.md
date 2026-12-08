# Neural Network from Scratch — C++17

**Machine Learning fundamentals · C++ · Python bindings · ITMO team coursework**

Реализация полносвязной нейронной сети для бинарной классификации с собственными матричными операциями, прямым и обратным распространением и Python-интерфейсом. Нейросеть реализована на C++, Python используется для подготовки данных, запуска экспериментов и визуализации.

## Features
- Классы Matrix, Dataset и Point.
- Настраиваемая топология полносвязной сети, функции активации ReLU и sigmoid.
- Forward pass, backpropagation, обучение и предсказание.
- Сохранение и загрузка весов JSON.
- Python bindings через pybind11.
- Скрипты обучения и визуализации, исходники тестов.

![Decision boundary](boundary_d1.png)

## Build (macOS)
C++17 compiler, CMake, Python 3 и Homebrew (для nlohmann-json).

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt pybind11
brew install nlohmann-json
cmake -S . -B build -Dpybind11_DIR="$(python -m pybind11 --cmakedir)"
cmake --build build
```

На других ОС установите nlohmann-json с доступным CMake package config. Текущий CMake собирает модуль `anaconda_nn`, не старый standalone executable.

## Smoke example
Из корня репозитория после сборки:

```bash
PYTHONPATH="$PWD/build" python - <<'PY'
import numpy as np
import anaconda_nn

X = np.array([[0., 0.], [0., 1.], [1., 0.], [1., 1.]])
y = np.array([[0.], [0.], [1.], [1.]])
net = anaconda_nn.NeuralNetwork([2, 16, 1], ["relu", "sigmoid"])
net.train(X, y, 500, 0.1)
print(net.predict(X))
PY
```

Для исходного эксперимента поместите свои CSV в `data/dataset1.csv`, `data/dataset2.csv`, `data/dataset3.csv` (бинарная целевая колонка target/label/Label/class либо последняя колонка), затем запустите `python scripts/train.py`. Датасеты не включены в репозиторий.

## Notes
Это учебный проект, не production-библиотека. В исходном train.py масштабирование выполняется до разделения данных; для строгой оценки нужно обучать scaler только на train. Defense-скрипт дообучает модель на оценочных данных, поэтому его результат не является независимой тестовой метрикой. Сохранены исходники тестов, но текущая CMake-конфигурация не подключает их как отдельную цель.

[Историческое описание лабораторных](docs/coursework.md) · [Портфолио](https://viktoriavodovozova.github.io/)
