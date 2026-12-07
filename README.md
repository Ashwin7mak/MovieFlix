
# 🎬 MovieFlix

A Netflix-inspired movie catalog application built using AngularJS,
JavaScript, HTML5, CSS3, and Bootstrap. The project demonstrates
component-based UI development, data binding, reusable services,
and responsive web design.

## 🚀 Live Demo

**[Launch MovieFlix](https://ashwin7mak.github.io/MovieFlix/)**

Hosted on GitHub Pages.

## ✨ Features

- Browse a catalog of 75 movies and TV series.
- Search movie titles within the current catalog page.
- Navigate through the movie catalog using pagination.
- View detailed movie information, including cast, genre,
  director, plot, runtime, and IMDb ratings.
- Interactive star rating interface.
- Sign-in and sign-up forms with client-side validation.
- Administrative interface for adding and editing movie details.
- Responsive UI using Bootstrap.

## 🛠️ Technology Stack

- **Frontend:** AngularJS, JavaScript, HTML5, CSS3
- **UI Framework:** Bootstrap 3, Angular UI Bootstrap
- **Data Source:** JSON
- **Architecture:** MVC, Controllers, Services, Dependency Injection
- **Deployment:** GitHub Pages
- **Version Control:** Git, GitHub

## 🏗️ Application Architecture

The application follows AngularJS architectural patterns
with separation of concerns:

- **Controllers:** Manage application state, user interactions,
  pagination, and movie details.
- **Services:** Handle data retrieval and reusable business logic.
- **Views:** Render dynamic UI using AngularJS directives
  and data binding.
- **Data Layer:** Local JSON datasets containing movie information.

## 📂 Project Structure

```
MovieFlix/
├── css/
├── img/
├── js/
│   ├── controller/
│   │   ├── admin.js
│   │   └── browse.js
│   └── services/
│       └── catalogService.js
├── Data_MoviesList&Comments/
├── index.html
├── admin.html
├── browse.html
├── signin.html
├── signup.html
└── README.md
```

## 💻 Getting Started

### Clone the repository

```bash
git clone https://github.com/Ashwin7mak/MovieFlix.git
cd MovieFlix
```

### Run locally

```bash
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser.

## 📌 Project Notes

MovieFlix is a frontend learning project demonstrating
AngularJS application development. Authentication and
administration are UI prototypes without backend persistence.

## 👨‍💻 Author

**Ashwin Kumar Muthukumar**

- [GitHub](https://github.com/Ashwin7mak)
- [LinkedIn](https://www.linkedin.com/in/ashwinkumarmuthukumar/)
