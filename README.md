# Recipe Discovery App

A modern Android app built with Jetpack Compose for exploring food recipes and categories using TheMealDB API.

## ✨ Features

- **Recipe Categories**: Browse various food categories
- **Modern UI**: Jetpack Compose with Material Design 3
- **Smooth Loading**: Custom shimmer effects during data fetch
- **Navigation**: Seamless screen transitions
- **Error Handling**: User-friendly error states

## 🛠️ Tech Stack

- **Kotlin** - Programming language
- **Jetpack Compose** - Declarative UI
- **Retrofit & Coroutines** - Networking
- **Coil** - Image loading
- **Navigation Compose** - In-app navigation

## 📱 Screens

### Home Screen
- List of recipe categories
- Category images and names
- Shimmer loading animation
- Error handling

### Detail Screen
- Category description
- High-quality category image
- Scrollable content

## 🏗️ Architecture

## 📁 Project Structure

eu.tutorials.myrecipeapp/
├── ApiService.kt # Retrofit API configuration
├── Category.kt # Data models
├── CategoryDetailScreen.kt # Detail screen UI
├── MainActivity.kt # App entry point
├── MainViewModel.kt # Business logic & state management
├── RecipeApp.kt # Navigation setup
├── RecipeScreen.kt # Main screen with shimmer
└── Screen.kt # Navigation routes



## 🔧 API Integration

Uses TheMealDB API:
- Base URL: `https://www.themealdb.com/api/json/v1/1/`
- Endpoint: `categories.php`
- Automatic JSON parsing with Gson


### Data Models
```kotlin
data class Category(
    val idCategory: String,
    val strCategory: String,
    val strCategoryThumb: String,
    val strCategoryDescription: String
)
```

📦 Dependencies
```
// Core Android
implementation("androidx.core:core-ktx")
implementation("androidx.lifecycle:lifecycle-runtime-ktx")

// Compose
implementation("androidx.activity:activity-compose")
implementation("androidx.compose.ui:ui")
implementation("androidx.compose.material3:material3")
implementation("androidx.navigation:navigation-compose")

// Networking
implementation("com.squareup.retrofit2:retrofit")
implementation("com.squareup.retrofit2:converter-gson")

// Image Loading
implementation("io.coil-kt:coil-compose")

```
✨ UI Features
Custom shimmer loading animation

Responsive layout design

Smooth image loading with Coil

Scrollable content areas

Material Design 3 components

🚀 Getting Started
Clone the repository

Open in Android Studio

Build and run the app

Explore recipe categories
