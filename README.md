# 💫 User Profiles App (Flutter)

A modern and professional **Flutter application** that fetches and displays user data from a public REST API.  
It includes an **animated splash screen**, **clean UI**, and **API integration** using the `http` package.

---

## ✨ Features

✅ Beautiful **animated splash screen** with gradient background  
✅ **Fetches live user data** from [JSONPlaceholder API](https://jsonplaceholder.typicode.com/users)  
✅ Displays users in a **scrollable, card-based layout**  
✅ Includes **profile details screen** with user info (email, phone, address, etc.)  
✅ Handles **loading states** and **API errors gracefully**  
✅ Pull-to-refresh functionality for updated data  
✅ **Cute and professional design** with Material 3 theme support

---

## 📱 Screenshots

| Splash Screen | User List | User Details |
|----------------|------------|---------------|
| ![Splash Screen](assets/images/cute_avatar.png) | ![User List](https://i.pravatar.cc/100?img=1) | ![User Detail](https://i.pravatar.cc/100?img=2) |

*(Replace these with your actual screenshots when available.)*

---

## 🛠️ Technologies Used

- **Flutter** (v3.22 or higher)
- **Dart**
- **http** package for REST API integration
- **Material Design 3**
- **JSON data parsing**
- **Animated Splash Screen**

---

## 📦 Installation & Setup

Follow these steps to run the app locally:

### 1️⃣ Clone the repository
```bash
git clone https://github.com/nimra-ijaz1/user_profiles_app.git
cd user_profiles_app
```

### 2️⃣ Install dependencies
```bash
flutter pub get
```

### 3️⃣ Run the app
```bash
flutter run
```

---

## 🌐 API Information

The app uses the **JSONPlaceholder** public API to fetch fake user data.

**Endpoint:**
```
https://jsonplaceholder.typicode.com/users
```

Each user object includes:
```json
{
  "id": 1,
  "name": "Leanne Graham",
  "email": "Sincere@april.biz",
  "phone": "1-770-736-8031 x56442",
  "website": "hildegard.org",
  "company": { "name": "Romaguera-Crona" },
  "address": { "street": "Kulas Light", "city": "Gwenborough" }
}
```

---

## 🧭 App Flow

1. **Splash Screen**
    - Displays a cute gradient background, app icon, and loading animation.
    - Automatically navigates to the User List after 3 seconds.

2. **User List Screen**
    - Fetches user data from the API using the `http` package.
    - Displays each user in a clean, rounded **card** layout.
    - Includes profile pictures from [i.pravatar.cc](https://i.pravatar.cc).

3. **User Detail Screen**
    - Shows detailed information for each user: email, phone, company, and address.
    - Displays a larger profile picture and stylized cards for info.

---

## 🎯 Learning Objectives (Week 4)

* Understand how to **fetch data from RESTful APIs**.
* Learn to **parse and display JSON data** in Flutter.
* Handle **network requests**, **error states**, and **loading indicators**.
* Implement **UI transitions and navigation** between screens.
* Add a **custom splash screen** for a professional look.

---

## 🚀 Future Enhancements

* Add search functionality for users 🔍
* Include pagination or infinite scrolling 📜
* Add real profile images and background gradients 🖼️
* Store API results locally with caching 📦
* Support dark mode 🌙

---

## 👩‍💻 Author

**Developed by:** Nimra Ijaz  
📧 *[nimraijaz@example.com](mailto:nimraijaz@example.com)*  
💼 [GitHub](https://github.com/nimra-ijaz1)

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and share.

---

> 🌟 *"Made with Flutter, love, and a dash of pastel magic!"* 💙
