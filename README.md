# Flutter Kelime Üretici Uygulaması (Namer App)

Bu proje, Flutter'ın resmi "Get Started" (Flutter'a Başlarken) dokümantasyonu takip edilerek oluşturulmuş bir kelime üretici uygulamasıdır.

Uygulamanın temel amacı, `provider` paketi kullanarak Flutter'da **durum yönetimini (state management)** öğrenmektir.

##  Temel Özellikler

* **Rastgele Kelime Üretme:** `english_words` paketini kullanarak rastgele İngilizce kelime çiftleri (örn: "big table") üretir.
* **Favorilere Ekleme:** Kullanıcının üretilen kelimeleri beğenmesine ("Like") ve bir favori listesine eklemesine olanak tanır.
* **Durum Yönetimi:** Beğenilen kelimelerin listesini ve o anki kelimeyi, `ChangeNotifier` ve `Provider` kullanarak tüm uygulama genelinde yönetir.
* **İki Sayfalı Navigasyon:**
    1.  **Ana Sayfa (Home):** Kelimelerin üretildiği ve beğenildiği sayfa.
    2.  **Favoriler (Favorites):** Sadece beğenilen kelimelerin listelendiği sayfa.
* **Duyarlı Menü:** Ekran genişliğine göre `NavigationRail` menüsünü kullanarak iki sayfa arasında geçiş sağlar.

##  Kullanılan Teknolojiler

* **Flutter & Dart:** Ana geliştirme platformu.
* **`provider` Paketi:** Basit ve etkili bir state management (durum yönetimi) çözümü için kullanıldı.
* **`english_words` Paketi:** Rastgele kelime çiftleri oluşturmak için kullanıldı.
* **`Material 3` Tasarımı:** Modern ve şık bir görünüm için Flutter'ın varsayılan tasarım sistemi kullanıldı.

---

# Flutter Name Generator App (Namer App)

This project is a name generator application built by following Flutter's official "Get Started" documentation.

The primary goal of this app is to learn and demonstrate **state management** in Flutter using the `provider` package.

##  Key Features

* **Random Word Generation:** Uses the `english_words` package to generate random English word pairs (e.g., "big table").
* **Add to Favorites:** Allows the user to "Like" the generated words and add them to a persistent favorites list.
* **State Management:** Manages the list of favorite words and the current word across the entire application using `ChangeNotifier` and `Provider`.
* **Two-Page Navigation:**
    1.  **Home Page:** The page where words are generated and liked.
    2.  **Favorites Page:** A page that lists *only* the liked words.
* **Responsive Menu:** Uses a `NavigationRail` to switch between the two pages, providing a responsive layout.

##  Technologies Used

* **Flutter & Dart:** The core development platform.
* **`provider` Package:** Used for a simple and effective state management solution.
* **`english_words` Package:** Used to generate the random word pairs.
* **`Material 3` Design:** Utilizes Flutter's default design system for a modern look and feel.