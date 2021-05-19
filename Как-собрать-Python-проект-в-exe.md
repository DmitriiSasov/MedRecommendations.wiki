## Для начала нужно установить библиотеку pyinstaller через терминал
`pip install pyinstaller`
## Затем, в том же терминале надо прописать следующую команду
`pyinstaller server.py --log-level WARN --clean --console --noconfirm --name ClinRec --distpath "C:\Users\danil\Desktop\ClinRecExe\ClinRecExe" --workpath "C:\Users\danil\Desktop\ClinRecExe\ClinRecExeTMP" --add-data "templates;templates" --add-data "static;static" --add-data "fonts;fonts" --add-data "wkhtmltopdf;wkhtmltopdf" --add-data "db_config.txt;.""`
## Теперь разберем ее
* --clean — убирает лишние файлы при создании exe, чтобы "облегчить" готовую сборку
* --console — делает приложение консольным, чтобы отслеживать состояние сервера
* --noconfirm — здесь для того, чтобы если мы делаем сборку в той же директории, где уже есть предыдущие сборки, он сразу заменял, не спрашивая
* --distpath — это путь, где будет лежать готовая сборка
* --workpath — путь с временными файлами
* --add-data —  здесь нужна для того, чтобы добавить важные папки в сборку, которые нужны для работы приложения (страницы сайта, шрифты, стили, скрипты, дополнительные библиотеки, конфигурация бд)

### P.S. Есть вот такая программа, которая представляет собой GUI-вариант pyinstaller. На нем собрать не получилось, но зато есть все описания команд, что удобно.
[auto-py-to-exe 2.9.0](https://pypi.org/project/auto-py-to-exe/)