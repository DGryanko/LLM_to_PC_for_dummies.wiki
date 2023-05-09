Одно из ключевых решений для запуска нейросетей.

TGW - это наше краткое название проекта https://github.com/oobabooga/text-generation-webui

Ключевые плюсы - работа на видеокарте + плагины.

## Быстрый старт TGW (версия 1)

https://habr.com/ru/articles/728298/

## Быстрый старт TGW (версия 2)

* Скачиваем [TGW windows installer](https://github.com/oobabooga/text-generation-webui/releases/download/installers/oobabooga_windows.zip)
* Распаковываем в корень диска (чтоб потом проблем не было)
* Запускаем `start_windows.bat`
* Выбираем наш путь: GPU - быстро, но надо хотя бы 6-8GB VRAM (желательно NVIDIA), CPU - медленнее, но если проц не совсем старый то можно запускать
* Все это качается в папку с самим TGW (~10-15 минут). Обновления могут что-то ломать - это нормально.
```
ERROR: Failed building wheel for hnswlib
Запускаем cmd_windows.bat и вводим:
conda install -c conda-forge hnswlib
Вводим Y, закрываем как установится
```
* Запускаем `update_windows.bat`
```
ERROR: Failed building wheel for quant-cuda - пока норма
```
* Запускаем опять `start_windows.bat`, выбираем либо одну из предложенных, либо вводим вариант L и вставляем ссылку на модель с HuggingFace
* Хорошая модель: `Aitrepreneur/vicuna-7B-1.1-GPTQ-4bit-128g`
* Все зеленое, открываем в браузере: [Светлая тема](http://127.0.0.1:7860/) / [Темная тема](http://127.0.0.1:7860/?__theme=dark)
* Уже можно общаться, у меня иногда видеокарта свистеть начинает - думаю тоже нормально =)

