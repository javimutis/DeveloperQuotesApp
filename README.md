# 📱 Developer Quotes App – MVVM + Clean Architecture Example

**Developer Quotes App** is a native Android application built with **Kotlin** that displays programming-related quotes in an elegant, interactive way.  
The project demonstrates **MVVM architecture**, **Clean Architecture principles**, **dependency injection with Dagger Hilt**, **local persistence with Room**, and **unit testing** for business logic.  
It also integrates a **CI/CD pipeline using GitHub Actions** to automatically build and test the project on every push or pull request.

<p align="center">
  <img src="assets/demo.gif" alt="App Demo" width="250"/>
</p>

---

## 👩‍🏫 What Does This App Do?

- Displays a **random programming quote** on launch.  
- Tap the screen to **load a new quote instantly**.  
- Quotes are fetched from **Firebase Realtime Database** and cached locally with **Room**.  
- Works **offline** using local storage.  
- Mark quotes as **favorites ❤️** and view them in a dedicated screen.  
- **Unit tests** ensure robust use case logic.  
- **GitHub Actions** pipeline runs tests automatically for every push/PR.  

---

## 🧠 MVVM + Clean Architecture Overview

The app follows a **modular, scalable design** separating data, business logic, and UI.

### 🧱 Model Layer
- `QuoteModel.kt` – Domain model (text, author, favorite flag).  
- `QuoteEntity.kt` – Room entity for local persistence.  

### 🌐 Network Layer
- `QuoteApiClient.kt` – Retrofit API client for Firebase.  
- `QuoteService.kt` – Executes network calls via `RetrofitHelper`.  

### 🗄️ Local Database (Room)
- `QuoteDao.kt` – Queries for insert, update, and favorite filtering (`getFavoriteQuotes()`).  
- `QuoteDatabase.kt` – Room database configuration.  

### 📦 Repository Layer
- `QuoteRepository.kt` – Data mediator between API, Room, and Use Cases.  
  - Fetches and caches quotes.  
  - Manages favorite state.  
  - Exposes favorites as `Flow<List<Quote>>`.  

### 🎯 Use Cases
- `GetQuotesUseCase.kt` – Fetch and store quotes from API.  
- `GetRandomQuoteUseCase.kt` – Select a random quote.  
- `SetFavoriteQuoteUseCase.kt` – Mark/unmark favorites.  
- `GetFavoriteQuoteUseCase.kt` – Stream favorite quotes from Room.  

### 👁️ View Layer
- `MainActivity.kt` – Hosts fragments.  
- `QuoteFragment.kt` – Displays current quote and favorite toggle.  
- `FavoriteQuotesFragment.kt` – Shows all favorites in a RecyclerView.  
- `FavoriteQuotesAdapter.kt` – RecyclerView adapter for favorites.  

### 🧠 ViewModel Layer
- `QuoteViewModel.kt` – Maintains current quote state and favorite logic.  
- `FavoriteQuotesViewModel.kt` – Exposes favorite list as `LiveData`.  

---

## 🧪 Unit Testing

The project includes **MockK-based unit tests** validating key use cases with coroutines:

- **`GetQuotesUseCaseTest.kt`** – API vs. local fallback logic.  
- **`GetRandomQuoteUseCaseTest.kt`** – Handles empty DB and random selection.  
- **`SetFavoriteQuoteUseCaseTest.kt`** – Correctly updates favorite state.  
- **`GetFavoriteQuoteUseCaseTest.kt`** – Emits only quotes with `isFavorite = true`.  

---

## ⚙️ CI/CD with GitHub Actions

The CI pipeline automatically:
- Builds the project using Gradle.  
- Runs all unit tests (`./gradlew test`).  
- Triggers on every push or pull request to `ci/cd` and `master` branches.  

This ensures **stability, code quality, and early issue detection.**

---

## 🧩 Dependency Injection with Dagger Hilt

The app uses **Hilt** for:  
- Injecting Retrofit, Room, and other services into ViewModels.  
- Reducing boilerplate and improving testability.  
- Providing modular configuration with `@Module` and `@InstallIn`.  

Key annotations:  
- `@HiltAndroidApp` – Application entry point.  
- `@Inject` – Field and constructor injection.  
- `@Module` + `@Provides` – Supplying dependencies (Retrofit, Room, API services).  

---

## 📡 Backend

- **Firebase Realtime Database** – Stores and serves quotes in JSON format.  
Example endpoint:  https://drawsomething-59328-default-rtdb.europe-west1.firebasedatabase.app/.json


---

## 🧰 Tech Stack

- **Kotlin**  
- **MVVM + Clean Architecture (simplified)**  
- **Room** for local persistence  
- **Dagger Hilt** for dependency injection  
- **ViewModel + LiveData**  
- **ViewBinding**  
- **Coroutines** for async operations  
- **Retrofit** for API communication  
- **Firebase Realtime Database**  
- **MockK** for unit testing  
- **GitHub Actions (CI/CD)**  

---

## 📖 Why This Project Matters

- Demonstrates **modern Android app architecture** with MVVM and Clean principles.  
- Shows **end-to-end data flow** from API to UI.  
- Includes **unit testing and CI/CD automation**.  
- Ideal reference for **Room, Retrofit, Hilt, Coroutines, and ViewModel** integration.  
- Great learning material or **starting point for production-ready apps**.  

---

## 🛠️ How to Run

1. Clone the repository.  
2. Open the project in **Android Studio**.  
3. Ensure an active internet connection (quotes load from Firebase on first run).  
4. Build and run on an emulator or physical device.  
5. After first load, the app works offline using cached data.  

---

**This project is designed as a learning resource and template for scalable Android apps. It can be expanded with navigation, pagination, quote sharing, UI polish, and more.**

