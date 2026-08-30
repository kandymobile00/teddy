# React Vite Firebase App

This project is a modern web application built using React and Vite, designed to connect to an existing Firebase project. It displays publicly readable data and adheres to strict security and design requirements.

## Features

- Responsive design that works on various devices
- Dark/light mode theming
- Fetches and displays data from Firebase
- Includes routing for different pages
- Error handling for non-existent routes

## Project Structure

```
react-vite-firebase-app
├── src
│   ├── components
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   └── DataDisplay.tsx
│   ├── pages
│   │   ├── Home.tsx
│   │   └── NotFound.tsx
│   ├── services
│   │   └── firebase.ts
│   ├── types
│   │   └── index.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── public
│   └── favicon.svg
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md
```

## Installation

1. Clone the repository:
   ```
   git clone <repository-url>
   ```

2. Navigate to the project directory:
   ```
   cd react-vite-firebase-app
   ```

3. Install dependencies:
   ```
   npm install
   ```

4. Set up your Firebase project and create a `.env` file based on the `.env.example` template.

5. Start the development server:
   ```
   npm run dev
   ```

## Usage

- Navigate to the home page to view the dashboard displaying data from Firebase.
- Use the navigation links in the header to explore different sections of the application.
- If you encounter a non-existent route, a 404 error page will be displayed.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request for any enhancements or bug fixes.

## License

This project is licensed under the MIT License. See the LICENSE file for more details.