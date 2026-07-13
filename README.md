# EducationalPlatformDesktop
Десктопный клиент образовательной платформы на WPF. Приложение включает вход в систему, курсы, уроки, тесты, прогресс и сертификаты.
В этом репозитории находится только WPF-клиент и клиентская логика.
Backend-сервис, база данных и Docker-окружение являются внешними зависимостями.
## Prerequisites
- Visual Studio 2022 or later
- .NET SDK / required runtime
- Docker
- Running backend web service
- Access to the backend API and database provided by the project environment
## Features
- User login screen
- Course browsing
- Lesson viewing
- Test passing flow
- Test result screen
- Progress tracking
- Certificate view
- Profile section
## Tech stack
- C#
- .NET
- WPF
- MVVM
- XAML
- API client
- Converters
## Architecture
- `Api` contains API client and DTO contracts
- `Models` contains application domain models
- `ViewModels` drives screen logic and state
- `Views` contains WPF windows and pages
- `Converters` supports WPF bindings
- `Mocks` stores mock data for demo mode
## Screenshots
![Login screen](assets/screenshots/login.png)
![Home screen](assets/screenshots/home.png)
![Courses screen](assets/screenshots/courses.png)
![Lesson screen](assets/screenshots/lesson.png)
![Test screen](assets/screenshots/test.png)
![Certificate screen](assets/screenshots/certificate.png)
![Profile screen](assets/screenshots/profile.png)
## How to run
1. Start Docker.
2. Launch the backend web service and database environment.
3. Make sure the API is available at the configured address.
4. Open `EducationalPlatformDesktop.slnx` in Visual Studio.
5. Restore packages.
6. Build the solution.
7. Start the WPF client.
## Мой вклад
- Разработала WPF-клиент
- Реализовала экран входа в систему
- Сделала навигацию между экранами
- Оформила ViewModel-логику
- Подключила клиент к готовому backend API
- Реализовала интерфейсы для курсов, уроков, тестов, прогресса и сертификатов
