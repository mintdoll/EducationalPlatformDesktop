# EducationalPlatformDesktop

## О проекте
EducationalPlatformDesktop - это WPF-клиент для образовательной платформы.  
Приложение работает с внешним backend-сервисом и использует его API для получения и отправки данных.
В этом репозитории находится только WPF-клиент и клиентская логика.  
Backend-сервис, база данных и Docker-окружение были предоставлены отдельно.

## Как запустить

### Требования
- Visual Studio 2022 или новее
- .NET SDK / необходимый runtime
- Docker
- Запущенный backend-сервис
- Доступ к API, который использует приложение

### Порядок запуска
1. Запустить Docker.
2. Поднять backend-сервис и базу данных.
3. Убедиться, что API доступно по нужному адресу.
4. Открыть `EducationalPlatformDesktop.slnx` в Visual Studio.
5. Восстановить NuGet-пакеты.
6. Собрать решение.
7. Запустить WPF-клиент.

## Мой вклад
- Разработала WPF-клиент
- Реализовала экран входа в систему
- Сделала навигацию между экранами
- Оформила ViewModel-логику
- Подключила клиент к готовому backend API
- Реализовала интерфейсы для курсов, уроков, тестов, прогресса и сертификатов

## Screenshots
![Login screen](EducationalPlatformDesktop/assets/screenshots/login.png)
![Home screen](EducationalPlatformDesktop/assets/screenshots/home.png)
![Courses screen](EducationalPlatformDesktop/assets/screenshots/courses.png)
![Lesson screen](EducationalPlatformDesktop/assets/screenshots/lesson.png)
![Test screen](EducationalPlatformDesktop/assets/screenshots/test.png)
![Progress screen](EducationalPlatformDesktop/assets/screenshots/progress.png)
![Certificate screen](EducationalPlatformDesktop/assets/screenshots/certificate.png)
![Profile screen](EducationalPlatformDesktop/assets/screenshots/profile.png)
