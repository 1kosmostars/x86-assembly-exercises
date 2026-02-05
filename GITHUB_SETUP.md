# Инструкция по публикации проекта на GitHub

## 📦 Шаг 1: Подготовка файлов

Убедитесь, что у вас есть следующие файлы в папке проекта:
- `ikomTasm8086.asm` - основной файл с кодом
- `README.md` - описание на английском
- `README.ru.md` - описание на русском
- `.gitignore` - список игнорируемых файлов

## 🌐 Шаг 2: Создание репозитория на GitHub

### Через веб-интерфейс GitHub:

1. Зайдите на [github.com](https://github.com) и войдите в свой аккаунт
2. Нажмите кнопку `+` в правом верхнем углу → `New repository`
3. Заполните форму:
   - **Repository name**: `x86-assembly-exercises` (или любое другое название)
   - **Description**: `Educational x86 assembly programming exercises with TASM`
   - **Visibility**: 
     - ✅ **Public** - если хотите сделать код открытым
     - ⭕ **Private** - если хотите ограничить доступ
   - **Initialize repository**:
     - ⬜ НЕ ставьте галочку "Add a README file" (у нас уже есть README)
     - ⬜ НЕ добавляйте .gitignore (у нас уже есть)
     - ⬜ НЕ добавляйте лицензию (можно добавить позже)

4. Нажмите **Create repository**

## 💻 Шаг 3: Инициализация локального репозитория

Откройте терминал/командную строку в папке с проектом и выполните:

```bash
# Инициализация Git репозитория
git init

# Добавление всех файлов в индекс
git add .

# Создание первого коммита
git commit -m "Initial commit: x86 assembly exercises"

# Переименование ветки в main (если нужно)
git branch -M main

# Добавление ссылки на удалённый репозиторий
# ЗАМЕНИТЕ <username> на ваш username GitHub
git remote add origin https://github.com/<username>/x86-assembly-exercises.git

# Отправка кода на GitHub
git push -u origin main
```

### Альтернатива через SSH (если настроен SSH ключ):

```bash
git remote add origin git@github.com:<username>/x86-assembly-exercises.git
git push -u origin main
```

## ⚙️ Шаг 4: Рекомендуемые настройки репозитория

После создания репозитория на GitHub:

### 4.1 Добавить темы (Topics)

Зайдите в Settings → нажмите ⚙️ рядом с About → добавьте темы:
- `assembly`
- `x86`
- `tasm`
- `dos`
- `turbo-assembler`
- `assembly-language`
- `education`

### 4.2 Настроить описание

В разделе **About** добавьте:
- ✅ Description: `Educational x86 assembly programming exercises using TASM`
- ✅ Website: (если есть)
- ✅ Topics: (как указано выше)

### 4.3 (Опционально) Добавить лицензию

Если хотите добавить лицензию:
1. Создайте файл `LICENSE`
2. Для образовательных проектов подходит **MIT License**

## 🎨 Шаг 5: Улучшение README (опционально)

Можно добавить бейджи в начало README.md:

```markdown
# x86 Assembly Exercises Collection (TASM)

![Assembly](https://img.shields.io/badge/Assembly-x86-blue)
![TASM](https://img.shields.io/badge/TASM-Turbo%20Assembler-green)
![DOS](https://img.shields.io/badge/DOS-16--bit-red)
```

## 📋 Шаг 6: Структура файлов в репозитории

Итоговая структура:

```
x86-assembly-exercises/
├── .gitignore
├── README.md          (английская версия)
├── README.ru.md       (русская версия)
├── ikomTasm8086.asm   (основной код)
└── LICENSE            (опционально)
```

## 🔄 Шаг 7: Дальнейшая работа с репозиторием

### Внесение изменений:

```bash
# Просмотр изменённых файлов
git status

# Добавление изменений
git add .

# Коммит с описанием
git commit -m "Описание изменений"

# Отправка на GitHub
git push
```

### Создание веток:

```bash
# Создать новую ветку для экспериментов
git checkout -b feature/new-exercise

# Вернуться на main
git checkout main
```

## 🆘 Возможные проблемы

### Проблема: "Permission denied (publickey)"
**Решение**: Используйте HTTPS вместо SSH или настройте SSH ключ

### Проблема: "Repository not found"
**Решение**: Проверьте правильность username и названия репозитория

### Проблема: "Updates were rejected"
**Решение**: 
```bash
git pull origin main --rebase
git push origin main
```

## ✅ Проверка

После выполнения всех шагов:
1. Зайдите на `https://github.com/<username>/x86-assembly-exercises`
2. Убедитесь, что все файлы загружены
3. Проверьте, что README отображается корректно

## 🔗 Полезные ссылки

- [GitHub Desktop](https://desktop.github.com/) - графический интерфейс для Git
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)

---

**Готово!** Ваш проект на ассемблере теперь на GitHub! 🎉
