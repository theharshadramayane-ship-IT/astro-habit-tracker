# Astro Starter Kit: Minimal

```sh
npm create astro@latest -- --template minimal
```

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
├── src/
│   └── pages/
│       └── index.astro
└── package.json
```

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

Any static assets, like images, can be placed in the `public/` directory.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).


# Habit Tracker with Streaks

A high performance, interactive web application designed to help users build and maintain daily habits. Built with Astro and Tailwind CSS, this project focuses on complex date logic, client side state management, and a seamless user experience.

## Core Features

- **Add and Delete Habits:** Users can create new habits and manage their existing ones.
- **Daily Check In:** A one click toggle to mark a habit as completed for the current day.
- **Streak Calculation:** Automatically calculates the current streak and the best streak (longest streak) for every habit.
- **7 Day Heatmap:** A visual representation of the last 7 days to help users track their consistency.
- **Daily Progress Tracker:** A real time percentage showing how many habits have been completed today.
- **Local Storage Persistence:** All user data is saved locally in the browser, ensuring privacy and instant load times.
- **Responsive Design:** Fully responsive layout built with Tailwind CSS.

## Technical Architecture

This project is built entirely on the frontend using Astro and Vanilla JavaScript.

### Date and Streak Logic
The most complex part of this application is the `dateHelpers.ts` utility. It handles:
1. **Timezone independent dates:** Converting dates to `YYYY-MM-DD` strings to prevent timezone offsets from breaking the streak logic.
2. **Current Streak:** Checking if the last completed date was either today or yesterday. If not, the streak is reset to zero.
3. **Best Streak:** Iterating through all historical dates to find the longest sequence of consecutive days.

### State Management
The application relies on the browser's `localStorage` API. The state is stored as an array of JSON objects. When a user interacts with the UI, the state is updated, saved to `localStorage`, and the UI is re rendered instantly without a page reload.

## Project Structure

```text
astro-habit-tracker/
├── src/
│   ├── components/         # Reusable UI components
│   │   ├── Header.astro    # Top navigation bar
│   │   └── HabitCard.astro # UI for individual habits
│   ├── layouts/
│   │   └── Layout.astro    # Base HTML shell
│   ├── pages/
│   │   └── index.astro     # Main application page and logic
│   ├── styles/
│   │   └── global.css      # Tailwind configuration
│   └── utils/
│       └── dateHelpers.ts  # Complex date and streak algorithms
└── astro.config.mjs        # Astro configuration

# Habit Tracker with Streaks

A high performance, interactive web application designed to help users build and maintain daily habits. Built with Astro and Tailwind CSS, this project focuses on complex date logic, client side state management, and a seamless user experience.


## Core Features

- **Add and Delete Habits:** Users can create new habits and manage their existing ones.
- **Daily Check In:** A one click toggle to mark a habit as completed for the current day.
- **Streak Calculation:** Automatically calculates the current streak and the best streak (longest streak) for every habit.
- **7 Day Heatmap:** A visual representation of the last 7 days to help users track their consistency.
- **Daily Progress Tracker:** A real time percentage showing how many habits have been completed today.
- **Local Storage Persistence:** All user data is saved locally in the browser, ensuring privacy and instant load times.
- **Responsive Design:** Fully responsive layout built with Tailwind CSS.


## Technical Architecture

This project is built entirely on the frontend using Astro and Vanilla JavaScript.

### Date and Streak Logic
The most complex part of this application is the streak calculation logic. It handles:
1. **Timezone independent dates:** Converting dates to `YYYY-MM-DD` strings to prevent timezone offsets from breaking the streak logic.
2. **Current Streak:** Checking if the last completed date was either today or yesterday. If not, the streak is reset to zero.
3. **Best Streak:** Iterating through all historical dates to find the longest sequence of consecutive days.

### State Management
The application relies on the browser's `localStorage` API. The state is stored as an array of JSON objects. When a user interacts with the UI, the state is updated, saved to `localStorage`, and the UI is re rendered instantly without a page reload.



## Project Structure

```text
astro-habit-tracker/
├── public/
│   └── favicon.svg         # Custom site icon
├── src/
│   ├── components/         # Reusable UI components
│   │   └── Header.astro    # Top navigation bar
│   ├── layouts/
│   │   └── Layout.astro    # Base HTML shell and footer
│   ├── pages/
│   │   └── index.astro     # Main application page and all logic
│   └── styles/
│       └── global.css      # Tailwind configuration
└── astro.config.mjs        # Astro configuration




## Getting Started

To run this project locally, follow these steps:

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/astro-habit-tracker.git


   
## Future Roadmap

- **Backend Integration:** Moving data from `localStorage` to a PostgreSQL database using Supabase for cross device sync.
- **User Authentication:** Adding login functionality to secure user data.
- **Monthly View:** Expanding the 7 day heatmap into a full monthly calendar view.
- **Notifications:** Adding browser push notifications to remind users to complete their habits.

---
*Built with extreme attention to detail by [Your Name]*