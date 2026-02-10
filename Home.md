## Понятийный аппарат
- **Механика** (Lua Script) – скрипт, описывающий логику и поведений той или иной разновидности игры (пример механики: Пол - это лава)
- **Игра** (Game Json) – конкретные начальные условия игры или уровни для обработки скриптом (пример игры: Пол - это лава #1 с конкретными этапами и рисунками лавы)
- **Конфиг игры** (Config Json) – настройки, которые может поменять администратор перед стартом игры (пример: скорость анимации лавы, количество жизней)
- **Пиксель** (Pixel) – светодиодная ячейка на полу, оснащенная датчиками нажатия, размерность игрового поля задается обязательными параметрами Cols & Rows
- **Кнопка** (Button) – светодиодная настенная кнопка, тоже может участвовать в игре, задаются массивом Buttons и отображаются вокруг поля под номерами K1 - K78
- **Нажатие** (Click, подсвечивается зеленым) – событие нажатия (true) или отпускания (false) на пиксель/кнопку, превышающее заданный порог веса
- **Дефект** (Defect, подсвечивается красным) – вывод пикселя/кнопки из игры ввиду неисправности, на такие пиксели/кнопки не должны назначаться задания в играх

## Доступные [библиотеки](https://github.com/pixel-quest/pixel-games/wiki/Библиотеки)
  - [log](https://github.com/pixel-quest/pixel-games/wiki/Библиотеки#log) – содержит функцию _.print()_, которая печатает сообщение в консоль разработчика в браузере
  - [inspect](https://github.com/pixel-quest/pixel-games/wiki/Библиотеки#inspect) – порт библиотеки [kikito/inspect.lua](https://github.com/kikito/inspect.lua) для человекочитаемого вывода, например _log.print(inspect(table))_
  - [help](https://github.com/pixel-quest/pixel-games/wiki/Библиотеки#help) – содержит функции глубокого и неглубокого копирования таблицы
  - [json](https://github.com/pixel-quest/pixel-games/wiki/Библиотеки#json) – методы кодировани/декодирования JSON
  - [time](https://github.com/pixel-quest/pixel-games/wiki/Библиотеки#time) – методы получения времени в unix формате
  - [audio](https://github.com/pixel-quest/pixel-games/wiki/Библиотеки#audio) – методы проигрывания аудио
  - [smoke](https://github.com/pixel-quest/pixel-games/wiki/Библиотеки#smoke) – методы взаимодействия с дым-машиной
  - [colors](https://github.com/pixel-quest/pixel-games/wiki/Библиотеки#colors) – константы цветов и яркости
  - [math](https://github.com/pixel-quest/pixel-games/wiki/Библиотеки#math) – стандартные функции библиотеки math
  - [avonlib](https://github.com/pixel-quest/pixel-games/wiki/Библиотеки#avonlib) – большая библиотека от нашего разработчика, см. [avonlib.lua](https://github.com/pixel-quest/pixel-games/blob/main/avonlib.lua)

## Базовая структура [Lua скрипта](https://github.com/pixel-quest/pixel-games/blob/main/template_v1/template_v1.lua)
- **Локальные переменные:**
  - Таблица [GameObj](#) – заполняется из Game Json, должна обязательно содержать поля Cols x Rows для задания размера пола
  - Таблица [GameConfigObj](#) – заполняется из Config Json, настройки игры перед стартом (сложность, скорость, очки, жизни и т.д)
  - Таблица [GameStats](#) – информация для отображения на табло (время, жизни, очки, цвета)
  - Таблица [GameResults](#) – результат завершения игры, возвращается в последнем вздохе _NextTick()_

- **Обязательные функции:**
  - [StartGame(gameJson, gameConfigJson)](#) – инициализация игры, на входе Game Json и Config Json
  - [NextTick()](#) – тик игрового мира, здесь вся основная логика
  - [RangeFloor(setPixel, setButton)](#) – забор снапшота пола, вызывается следом за _NextTick()_
  - [GetStats()](#) – забор статистики игры, вызывается следом за _RangeFloor()_
  - [PauseGame()](#) – событие паузы игры
  - [ResumeGame()](#) – событие снятия игры с паузы
  - [SwitchStage()](#) – рычаг админа для переключения этапа, может быть полезен в некоторых играх
  - [PixelClick(click)](#) – событие клика/отпускания пикселя
  - [ButtonClick(click)](#) – событие клика/отпускания кнопки
  - [DefectPixel(defect)](#) – событие дефектовки/раздефектовки пикселя
  - [DefectButton(defect)](#) – событие дефектовки/радефектовки кнопки

## Часто задаваемые вопросы [FAQ](https://github.com/pixel-quest/pixel-games/wiki/FAQ)
