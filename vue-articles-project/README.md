# Vue Articles Project

## Overview
This project is a Vue.js application designed for writing and displaying articles. It features a clean and responsive layout, allowing users to navigate through a list of articles, view individual articles, and explore recent posts.

## Project Structure
```
vue-articles-project
├── public
│   └── index.html
├── src
│   ├── assets
│   ├── components
│   │   └── ArticleCard.vue
│   ├── data
│   │   └── posts.js
│   ├── router
│   │   └── index.js
│   ├── views
│   │   ├── Home.vue
│   │   ├── Blog.vue
│   │   └── Article.vue
│   ├── App.vue
│   └── main.js
├── package.json
├── README.md
└── vite.config.js
```

## Installation
1. Clone the repository:
   ```
   git clone <repository-url>
   ```
2. Navigate to the project directory:
   ```
   cd vue-articles-project
   ```
3. Install the dependencies:
   ```
   npm install
   ```

## Development
To start the development server, run:
```
npm run dev
```
This will launch the application in your default web browser.

## Features
- **Home View**: Displays a welcome message and a list of recent articles.
- **Blog View**: Lists all articles with options for filtering and sorting.
- **Article View**: Shows the full content of a selected article.

## Usage
- Navigate to the home page to see recent articles.
- Click on "Voir tous les articles" to view the blog page with all articles.
- Click on any article title to read the full content.

## Contributing
Contributions are welcome! Please submit a pull request or open an issue for any enhancements or bug fixes.

## License
This project is licensed under the MIT License.