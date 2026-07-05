#!/usr/bin/env bash

# Название: Локальный планировщик напоминаний
# Среда: Astra Linux

# Путь к локальному файлу хранения данных (в домашней директории пользователя)
DATA_FILE="$HOME/.local_reminders.json"

# Инициализация базы данных, если файл отсутствует или пуст
if [ ! -f "$DATA_FILE" ] || [ ! -s "$DATA_FILE" ]; then
    echo "[]" > "$DATA_FILE"
fi

# Функция вывода справки (--help)
show_help() {
    cat << EOF
Локальный планировщик напоминаний (Вариант 26)

Использование:
  $0 --add "Текст напоминания" --date YYYY-MM-DD --time HH:MM
  $0 --list
  $0 --done <ID>
  $0 --export <имя_файла.json|csv|txt>
  $0 --help

Параметры:
  --add       Добавить новое напоминание (требует --date и --time)
  --date      Дата в формате ГГГГ-ММ-ДД
  --time      Время в формате ЧЧ:ММ
  --list      Показать список активных (невыполненных) напоминаний
  --done      Отметить напоминание как выполненное по его ID
  --export    Экспортировать всё в файл (.txt, .csv, .json)
  --help      Показать эту справку

Примеры использования:
  $0 --add "Проверить отчеты" --date 2026-06-20 --time 10:00
  $0 --list
  $0 --done 3
  $0 --export reminders.json
EOF
}

# Функция корректной обработки ошибок выполнения
error_exit() {
    echo "Ошибка: $1" > &2
    exit 1
}

# Функция генерации валидной JSON-строки
escape_json_string() {
    echo -n "$1" | sed 's/"/\\"/g'
}


# 1) Добавление напоминания
add_reminder() {
    local text="$1"
    local date="$2"
    local time="$3"

    # Валидация входных данных с помощью регулярных выражений
    [ -z "$text" ] && error_exit "Текст напоминания не может быть пустым."
    [[ ! "$date" =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}$ ]] && error_exit "Неверный формат даты (ожидается ГГГГ-ММ-ДД)."
    [[ ! "$time" =~ ^[0-9]{2}:[0-9]{2}$ ]] && error_exit "Неверный формат времени (ожидается ЧЧ:ММ)."

    # Чтение текущего ID (размера массива)
    local count
    count=$(grep -c '"id":' "$DATA_FILE")
    local new_id=$((count + 1))

    # Экранирование текста
    local escaped_text
    escaped_text=$(escape_json_string "$text")

    # Формирование новой записи
    local new_entry="  {\n    \"id\": $new_id,\n    \"text\": \"$escaped_text\",\n    \"date\": \"$date\",\n    \"time\": \"$time\",\n    \"status\": \"active\"\n  }"

    # Вставка в JSON-массив
    if [ "$count" -eq 0 ]; then
        echo -e "[\n$new_entry\n]" > "$DATA_FILE"
    else
        # Вставляем перед последней квадратной скобкой
        sed -i "$ s/]/,\n$new_entry\n]/" "$DATA_FILE"
    fi

    echo "Напоминание успешно добавлено (ID: $new_id)"
}

# 2) Просмотр активных напоминаний
list_reminders() {
    echo "=== Активные напоминания ==="
    echo -e "ID\t| Дата и время\t\t| Текст"
    echo "--------------------------------------------------------"
    
    # Парсинг простейшего JSON штатными средствами awk
    awk '
    /\{/ { id=""; text=""; dt=""; tm=""; st="" }
    /"id":/ { id=$2; gsub(/,/,"",id) }
    /"text":/ { text=$0; sub(/^[[:space:]]*"text":[[:space:]]*"/, "", text); sub(/",$/, "", text); sub(/"$/, "", text) }
    /"date":/ { dt=$2; gsub(/"|,/,"",dt) }
    /"time":/ { tm=$2; gsub(/"|,/,"",tm) }
    /"status":/ { 
        st=$2; gsub(/"|,/,"",st)
        if (st == "active") {
            printf "%s\t| %s %s\t| %s\n", id, dt, tm, text
        }
    }
    ' "$DATA_FILE"
}

# 3. Отметка напоминания как выполненного
mark_done() {
    local target_id="$1"
    [[ ! "$target_id" =~ ^[0-9]+$ ]] && error_exit "ID должен быть числом."

    # Проверяем, существует ли такой ID
    if ! grep -q "\"id\": $target_id," "$DATA_FILE"; then
        error_exit "Напоминание с ID $target_id не найдено."
    fi

    # Меняем статус в блоке нужного ID с помощью sed
    # Находим строку с id, и в следующем блоке до } меняем active на done
    sed -i "/\"id\": $target_id,/,/}/ s/\"status\": \"active\"/\"status\": \"done\"/" "$DATA_FILE"
    
    echo "Напоминание с ID $target_id отмечено как выполненное."
}

# 4. Экспорт списка напоминаний (.json, .csv, .txt)
export_reminders() {
    local filename="$1"
    [ -z "$filename" ] && error_exit "Не указано имя файла для экспорта."

    local ext="${filename##*.}"
    
    case "$ext" in
        json)
            cp "$DATA_FILE" "$filename" || error_exit "Не удалось записать файл."
            echo "Данные успешно экспортированы в JSON: $filename"
            ;;
        csv)
            echo "id,date,time,status,text" > "$filename"
            awk '
            /\{/ { id=""; text=""; dt=""; tm=""; st="" }
            /"id":/ { id=$2; gsub(/,/,"",id) }
            /"text":/ { text=$0; sub(/^[[:space:]]*"text":[[:space:]]*"/, "", text); sub(/",$/, "", text); sub(/"$/, "", text) }
            /"date":/ { dt=$2; gsub(/"|,/,"",dt) }
            /"time":/ { tm=$2; gsub(/"|,/,"",tm) }
            /"status":/ { 
                st=$2; gsub(/"|,/,"",st)
                printf "%s,%s,%s,%s,\"%s\"\n", id, dt, tm, st, text
            }
            ' "$DATA_FILE" >> "$filename"
            echo "Данные успешно экспортированы в CSV: $filename"
            ;;
        txt)
            echo "СПИСОК НАПОМИНАНИЙ" > "$filename"
            echo "==================" >> "$filename"
            awk '
            /\{/ { id=""; text=""; dt=""; tm=""; st="" }
            /"id":/ { id=$2; gsub(/,/,"",id) }
            /"text":/ { text=$0; sub(/^[[:space:]]*"text":[[:space:]]*"/, "", text); sub(/",$/, "", text); sub(/"$/, "", text) }
            /"date":/ { dt=$2; gsub(/"|,/,"",dt) }
            /"time":/ { tm=$2; gsub(/"|,/,"",tm) }
            /"status":/ { 
                st=$2; gsub(/"|,/,"",st)
                printf "[ID: %s] [%s %s] Статус: %s | %s\n", id, dt, tm, st, text
            }
            ' "$DATA_FILE" >> "$filename"
            echo "Данные успешно экспортированы в TXT: $filename"
            ;;
        *)
            error_exit "Неподдерживаемый формат расширения (разрешены: .json, .csv, .txt)."
            ;;
    esac
}

# --- Главный цикл обработки параметров ---

if [ $# -eq 0 ]; then
    show_help
    exit 0
fi

while [ $# -gt 0 ]; do
    case "$1" in
        --help)
            show_help
            exit 0
            ;;
        --add)
            shift
            TEXT_VAL="$1"
            ;;
        --date)
            shift
            DATE_VAL="$1"
            ;;
        --time)
            shift
            TIME_VAL="$1"
            ;;
        --list)
            list_reminders
            exit 0
            ;;
        --done)
            shift
            mark_done "$1"
            exit 0
            ;;
        --export)
            shift
            export_reminders "$1"
            exit 0
            ;;
        *)
            error_exit "Неизвестный параметр: $1. Используйте --help для справки."
            ;;
    esac
    shift
done

# Если был вызван --add, проверяем наличие всех сопутствующих флагов
if [ -n "$TEXT_VAL" ] || [ -n "$DATE_VAL" ] || [ -n "$TIME_VAL" ]; then
    if [ -z "$TEXT_VAL" ] || [ -z "$DATE_VAL" ] || [ -z "$TIME_VAL" ]; then
        error_exit "Для добавления напоминания необходимо указать все три параметра: --add, --date и --time."
    fi
    add_reminder "$TEXT_VAL" "$DATE_VAL" "$TIME_VAL"
fi
