![Luxury Hotel, by Hosam Dyab](docs/banner.webp)

# Luxury Hotel App

A modern and elegant Flutter application for luxury hotel booking and management.

## Screens

<table>
<tr><td><img src="https://github.com/user-attachments/assets/3991ed1a-762f-4c75-80bf-e7bd8f3a1dca" alt="Screen 1 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/abf14bc7-6144-4a4a-853e-3e226b3c79af" alt="Screen 2 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/1c6798d4-5d28-4a5e-8986-3e25abbb0bbd" alt="Screen 3 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/c0884a46-48c9-409c-80e7-d461cdfc92b2" alt="Screen 4 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/f641f7c1-e014-41b1-82a2-9d0f78b5897c" alt="Screen 5 of the Luxury Hotel app"></td></tr>
<tr><td><img src="https://github.com/user-attachments/assets/25350655-8136-4766-b6c3-53032da90d63" alt="Screen 6 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/5e1ccfae-9fe8-4868-90ed-38330f31fe04" alt="Screen 7 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/14f43ee6-1c17-47cd-a4d2-f09d4eb9c7c1" alt="Screen 8 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/3f8fd5cb-c2fb-4b31-8606-5678911f31bc" alt="Screen 9 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/72042b19-04b8-442a-a46c-36af90806780" alt="Screen 10 of the Luxury Hotel app"></td></tr>
<tr><td><img src="https://github.com/user-attachments/assets/f560f3d5-aa78-4d69-a889-2907c63491c2" alt="Screen 11 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/397ff1c7-9801-40f6-a449-ca6621ce7cbd" alt="Screen 12 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/456921cb-cc7e-4cf7-9442-ce1408305f53" alt="Screen 13 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/38117020-3cfa-4eaa-9582-9c2a783cc10e" alt="Screen 14 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/add773f9-8450-4398-888d-90624d908f57" alt="Screen 15 of the Luxury Hotel app"></td></tr>
<tr><td><img src="https://github.com/user-attachments/assets/dafd78ab-041d-46b7-8240-0a350ccad902" alt="Screen 16 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/8243eafb-1c61-43dd-8f1e-e24e660a9d9a" alt="Screen 17 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/9f9ae7aa-d81e-4039-8ad8-0da0372230a2" alt="Screen 18 of the Luxury Hotel app"></td><td><img src="https://github.com/user-attachments/assets/00a2fc7e-d8c1-41ef-91ff-601c683e0bd5" alt="Screen 19 of the Luxury Hotel app"></td></tr>
</table>

## How it works

```mermaid
flowchart LR
    subgraph UI[Screens]
        H[Home] --- S[Search] --- R[Room details] --- B[Booking] --- P[Payment]
    end
    UI --> PR[Providers: room, booking, payment, user, theme]
    PR --> SV[Services: booking, review, user]
    SV --> M[Models: room, booking, user]
```

## Features

- Beautiful and intuitive user interface
- Hotel room browsing and booking
- User authentication and profile management
- Secure payment integration
- Room availability checking
- Booking history and management
- High-quality image galleries
- Multi-platform support (iOS, Android, Web)

## Tech Stack

- Flutter 3.0+
- Provider for state management
- Dio for API communication
- Cached Network Image for efficient image loading
- Shared Preferences for local storage
- Image Picker for user media uploads

## Getting Started

### Prerequisites

- Flutter SDK (>=3.0.0)
- Dart SDK (>=3.0.0)
- Android Studio / VS Code
- Git

### Installation

1. Clone the repository:
```bash
git clone https://github.com/hosam-dyab/luxury_hotel.git
```

2. Install dependencies:
```bash
flutter pub get
```

3. Run the app:
```bash
flutter run
```

## Project Structure

```
lib/
├── global/         # Global configurations
├── layout/         # Layout components
├── models/         # Data models
├── providers/      # State management
├── screens/        # App screens
├── services/       # API and backend services
├── theme/          # App theming
└── widgets/        # Reusable widgets
```

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.
