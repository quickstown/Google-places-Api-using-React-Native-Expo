Автодополнение Google Places API на React Native Expo
Этот проект демонстрирует использование Google Places API для функции автодополнения в приложении на React Native, созданном с помощью Expo.

https://res.cloudinary.com/dzobi6ntc/image/upload/v1721110309/mockup2_kouuga.jpg

Возможности
Поиск с автодополнением с использованием Google Places API

Стилизованные поля ввода с обработкой состояния фокуса

Фоновое изображение и пользовательские стили

Предварительные требования
Установленные Node.js и npm

Ключ Google API (вам нужно сгенерировать собственный ключ в Google Cloud Console)

Установка
Клонируйте репозиторий:

bash
git clone https://github.com/MohIdrees-Mohammadi/Google-places-Api-using-React-Native-Expo.git
cd repo-name
Установите зависимости:

bash
npm install
Создайте файл .env в корне проекта и добавьте свой ключ Google API:

text
API_KEY=your-google-api-key
Запуск приложения
Запустите сервер разработки Expo:

npm start

Отсканируйте QR-код с помощью приложения Expo Go на мобильном устройстве или используйте эмулятор для запуска приложения.

Использование
Приложение содержит поле поиска, работающее на базе Google Places API. Вводите текст в поле ввода, чтобы получать подсказки автодополнения для мест. При выборе подсказки адрес будет выведен в консоль.

