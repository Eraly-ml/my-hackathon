# 🚀 Инструкция по развертыванию на GitHub Pages

## Шаг 1: Создайте репозиторий на GitHub

1. Перейдите на [GitHub](https://github.com)
2. Нажмите "New repository" (зеленая кнопка)
3. Заполните:
   - **Repository name**: `air-pollution-solution` (или любое другое имя)
   - **Description**: "Engineering solution for air pollution in Ust-Kamenogorsk"
   - **Public** (чтобы GitHub Pages работал бесплатно)
   - НЕ добавляйте README, .gitignore или license (у нас уже есть)
4. Нажмите "Create repository"

## Шаг 2: Подключите локальный репозиторий к GitHub

Откройте терминал в папке `/home/eraly/Downloads/NESH/air-pollution-solution` и выполните:

```bash
# Переименуйте ветку в main (если нужно)
git branch -M main

# Добавьте удаленный репозиторий (замените YOUR_USERNAME на ваш GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/air-pollution-solution.git

# Отправьте код на GitHub
git push -u origin main
```

**Пример:**
Если ваш username `eraly`, команда будет:
```bash
git remote add origin https://github.com/eraly/air-pollution-solution.git
```

## Шаг 3: Включите GitHub Pages

1. Перейдите в ваш репозиторий на GitHub
2. Нажмите **Settings** (вверху справа)
3. В левом меню выберите **Pages**
4. В разделе "Source":
   - **Branch**: выберите `main`
   - **Folder**: выберите `/ (root)`
5. Нажмите **Save**

## Шаг 4: Дождитесь развертывания

- GitHub автоматически начнет развертывание
- Процесс займет 1-3 минуты
- Вы увидите сообщение: "Your site is live at https://YOUR_USERNAME.github.io/air-pollution-solution/"

## Шаг 5: Откройте ваш сайт

Ваш сайт будет доступен по адресу:
```
https://YOUR_USERNAME.github.io/air-pollution-solution/
```

**Пример:**
Если ваш username `eraly`:
```
https://eraly.github.io/air-pollution-solution/
```

---

## 📝 Обновление сайта в будущем

Если вы захотите внести изменения:

```bash
# 1. Внесите изменения в файлы
# 2. Добавьте изменения в Git
git add .

# 3. Создайте коммит
git commit -m "Описание изменений"

# 4. Отправьте на GitHub
git push
```

GitHub Pages автоматически обновит сайт через 1-2 минуты.

---

## 🎨 Локальный просмотр

Чтобы просмотреть сайт локально перед публикацией:

```bash
# Перейдите в папку проекта
cd /home/eraly/Downloads/NESH/air-pollution-solution

# Запустите локальный сервер
python3 -m http.server 8080

# Откройте в браузере
# http://localhost:8080
```

---

## ✅ Готово!

Ваш сайт с инженерным решением для загрязнения воздуха в Усть-Каменогорске теперь доступен всему миру!

**Что включено:**
- ✅ Современный дизайн с анимациями
- ✅ Адаптивная верстка (работает на всех устройствах)
- ✅ Интерактивные элементы
- ✅ Все визуализации и графики
- ✅ Полная документация решения

**Поделитесь ссылкой:**
- С преподавателями
- В социальных сетях
- В резюме/портфолио
