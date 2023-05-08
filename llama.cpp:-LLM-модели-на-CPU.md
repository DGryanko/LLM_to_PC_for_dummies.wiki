* Качаем [последний скомпилированный релиз](https://github.com/ggerganov/llama.cpp/releases), для новых процессоров подходит AVX2. У кого постарше процы смотрим какие инструкции они поддерживают.
* Распаковываем в корень диска, чтобы меньше проблем было)
* Скачиваем модель в формате GGML (один *.bin файлик), например эту:
[camelids/llama-13b-supercot-ggml-q4_2](https://huggingface.co/camelids/llama-13b-supercot-ggml-q4_2)

Создаем файлик `start.bat`, там пишем следующее:
```
main --color -i --interactive-first --temp 0 -t 12 -r "### Human:" -c 2048 -n -1 --ignore-eos --repeat_penalty 1.2 --instruct -m llama-13b-supercot-ggml-q4_2.bin
```
* `-color` - выделять сообщения человека цветом
* `-t X` - количество потоков процессора
* `-m model` - файл модели