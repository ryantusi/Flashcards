# 🧠 Flashcards App

This is a **flashcards application** that allows users to create quizzes, add flashcards to them, and then study those flashcards. The project is built using **React** and **Redux Toolkit** for efficient state management, ensuring a smooth and organized user experience.

-----

## 🚀 Features

  * **Create Quizzes**: Users can create new quiz topics.
  * **Add Flashcards**: Flashcards can be created and associated with a specific quiz.
  * **Study Mode**: An interface is provided to browse through the flashcards for a selected quiz.
  * **Redux State Management**: The application's state (quizzes, topics, cards) is centrally managed using Redux.
  * **Component-Based UI**: The user interface is composed of modular and reusable React components.

-----

## 🛠️ Tech Stack

  * **Frontend**: React
  * **State Management**: Redux, Redux Toolkit
  * **Routing**: React Router
  * **Bundler**: Vite (based on the project structure, though `create-react-app` scripts are also present)

-----

## 📂 Project Structure

```
flashcards-app/
│
├── node_modules/
├── public/                 # Static assets
├── src/                    # Source code
│   ├── app/                # Redux store configuration
│   │   ├── App.js          # Main application component
│   │   ├── AppLayout.js    # Layout component for navigation
│   │   ├── routes.js       # React Router configuration
│   │   └── store.js        # Redux store
│   ├── components/         # Reusable UI components
│   │   ├── NewQuizForm.js
│   │   └── NewTopicForm.js
│   ├── data/
│   │   └── icons.js
│   ├── features/           # Redux slices and feature-specific components
│   │   ├── cards/
│   │   │   ├── Card.js
│   │   │   └── cardsSlice.js
│   │   ├── quizzes/
│   │   │   ├── Quiz.js
│   │   │   ├── Quizzes.js
│   │   │   └── quizzesSlice.js
│   │   └── topics/
│   │       ├── Topic.js
│   │       ├── Topics.js
│   │       └── topicsSlice.js
│   ├── index.css
│   ├── index.js
│   ├── package-lock.json
│   ├── package.json
│   ├── README.md
│   └── reportWebVitals.js
```

-----

## ⚙️ Installation & Setup

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/your-username/flashcards-app.git
    cd flashcards-app
    ```

2.  **Install dependencies:**

    ```bash
    npm install
    ```

3.  **Run the application:**

    ```bash
    npm start
    ```

    The app will be available at `http://localhost:3000` in your browser.