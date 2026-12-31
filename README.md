# Qwen3.5-9B Uncensored — дообучение в Google Colab под Python-утилиты

Готовый комплект для быстрого запуска QLoRA/LoRA-обучения без ручной настройки.

## Файлы в папке
- [qwen35_9b_utils_colab.ipynb](file:///d:/Projects/qwen35_colab_finetune/qwen35_9b_utils_colab.ipynb) — готовый ноутбук для Google Colab.
- [dataset_template.jsonl](file:///d:/Projects/qwen35_colab_finetune/dataset_template.jsonl) — рабочий шаблон датасета (5 полноценных Python-утилит в формате `messages`, дополняй своими примерами).

## Пошаговый запуск в Google Colab

1. Открой `https://colab.research.google.com/` → **Файл → Загрузить блокнот** → выбери `qwen35_9b_utils_colab.ipynb`.
2. Выбери GPU: **Среда выполнения → Сменить среду выполнения → A100** (лучше для BF16 LoRA на Qwen3.5; ~10–15 Compute Units/час) или **L4** (24 ГБ, ~4–5 CU/час).
3. Подготовь свой датасет (дополни `dataset_template.jsonl` своими задачами по утилитам) и переименуй в `dataset.jsonl`.
4. Положи `dataset.jsonl` либо в Google Drive: `MyDrive/qwen35_utils_finetune/dataset.jsonl`, либо в левую панель Colab (`/content/dataset.jsonl`).
5. Нажми **Среда выполнения → Выполнить все** (`Ctrl+F9`).
   - В ячейке 4 стоит `MIX_PUBLIC_PYTHON = 1000` (подмешивает 1000 чистых Python-примеров к твоим). Если у тебя уже есть 500+ своих примеров, поставь `MIX_PUBLIC_PYTHON = 0`.
6. По завершении (обычно 20–40 минут) готовый файл `Qwen3.5-9B-Utils-Uncensored-Q4_K_M.gguf` (~5,2 ГБ) автоматически сохранится в Google Drive:
   `MyDrive/qwen35_utils_finetune/gguf/`
7. Скачай `.gguf` на ПК в `C:\Users\vasya\.lmstudio\models\custom\Qwen3.5-9B-Utils\` и открывай в **LM Studio**.
