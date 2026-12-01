# Практическая работа №1

Требуются NVIDIA GPU, CUDA Toolkit с поддержкой C++20, совместимый компилятор, CMake, Ninja, Eigen3, Google Test, Google Benchmark, Python и Plotly.

Ubuntu (после установки CUDA Toolkit):

```bash
sudo apt install cmake ninja-build libeigen3-dev libgtest-dev libbenchmark-dev
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
./build/bench --benchmark_repetitions=5 --benchmark_out=results.json --benchmark_out_format=json
python -m pip install plotly
python plot.py results.json
```

Откройте complexity.html и speedup.html. Для максимального размера требуется около 192 МиБ для трёх массивов float на GPU и столько же для CPU. Запишите модели CPU/GPU, версии компилятора и CUDA. При необходимости задайте CMAKE_CUDA_ARCHITECTURES согласно GPU.

Бенчмарк GPU вызывает add_into — ту же вычислительную часть operator+, но с заранее выделенным результатом. CPU использует заранее выделенный результат Eigen. Таким образом исключены выделение, освобождение и передача памяти. CUDA Events измеряют интервал на устройстве, CPU — процессорное время Google Benchmark. Это не сравнение полного времени передачи данных и вычислений.

Внимание: не заменяйте объект Data через изменяемую ссылку Vector::data() и не переназначайте Vector::view(), пока используются общие представления: это может нарушить согласованность указателей. Интерфейс сохранён по диаграмме задания.

Проект не был собран и запущен в среде подготовки: CUDA Toolkit/GPU не подтверждены.
