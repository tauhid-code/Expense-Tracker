# AI-Powered Expense Tracker

An intelligent, full-stack expense tracking application built with the Next.js, Prisma, and PostgreSQL. This project leverages the power of Google's Gemini AI to provide users with smart financial insights and category suggestions.

**Live Demo:** [https://expense-next-ax96.vercel.app/](https://expense-next-ax96.vercel.app/)

## ✨ Key Features

- **Secure User Authentication:** Seamless and secure login and registration powered by Clerk.
- **Full CRUD Functionality:** Easily create, read, update, and delete expenses.
- **AI-Powered Category Suggestions:** Get intelligent suggestions for expense categories powered by the Gemini AI as you add transactions.
- **GenAI Financial Insights:** A dedicated "AI Insights" section where Gemini analyzes your overall spending and provides personalized feedback and patterns.
- **Interactive Dashboard:** Visualize your spending with dynamic and easy-to-understand charts.
- **Responsive Design:** Fully responsive and accessible on all devices, from mobile phones to desktops.

## 🛠️ Tech Stack

- **Frontend:** Next.js, React, Tailwind CSS, Chart.js
- **Backend:** Next.js (API Routes)
- **Database & ORM:** PostgreSQL, Prisma
- **Authentication:** Clerk
- **AI:** Google Gemini API

## 🚀 Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

You must have Node.js, npm (or yarn), and Docker (for PostgreSQL) installed on your machine.

### Local Development

1.  **Clone the repository**
    ```sh
    git clone [https://github.com/Rishabh503/expenseNext.git](https://github.com/Rishabh503/expenseNext.git)
    cd expenseNext
    ```

2.  **Install dependencies**
    ```sh
    npm install
    ```

3.  **Set up environment variables**
    Create a `.env` file in the root of the project and add the necessary environment variables. You can use the `.env.example` file as a template.
    ```env
    # Clerk Authentication
    NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
    CLERK_SECRET_KEY=

    # PostgreSQL Database (via Prisma)
    DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE?sslmode=require"

    # Google Gemini AI
    GEMINI_API_KEY=
    ```

4.  **Set up the database**
    Run the Prisma migrations to set up your database schema.
    ```sh
    npx prisma migrate dev
    ```

5.  **Run the development server**
    ```sh
    npm run dev
    ```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## 📸 Screenshots

*(It is highly recommended to add screenshots of your application here to showcase your work!)*

**Dashboard**
![Dashboard Screenshot](<path-to-your-screenshot.png>)

**AI Insights**
![AI Insights Screenshot](<path-to-your-screenshot.png>)


## 📬 Contact

Rishabh - [Your LinkedIn/Twitter] - [your-email@example.com]
