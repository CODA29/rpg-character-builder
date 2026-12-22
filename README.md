# RPG Character Builder ⚔️

RPG Character Builder is an interactive web application built with Angular 18 that allows users to create and organize fantasy role-playing game characters. The application provides a themed interface where users can explore players, create characters, manage guild-related content, and browse fictional character factions.

Built with Angular, TypeScript, and a lightweight Node.js HTTP service, the project demonstrates component-based frontend development, client-side routing, form validation, authentication state management, and HTTP API integration.

## Project Overview

The goal of this project was to build an interactive RPG-themed application while applying modern web development concepts and strengthening full-stack development skills.

The application uses Angular's standalone component architecture to organize its frontend functionality. Angular Router manages navigation, while Angular services handle authentication state and application-level functionality.

A separate Node.js HTTP server provides a REST-style endpoint for retrieving character faction information in JSON format.

## Features

- **Character Creation:** Create fantasy characters by providing a name, selecting a gender, and choosing a character class.
- **Character Classes:** Choose from available character classes, including Mage, Rogue, and Warrior.
- **Character Display:** Display created character information through reusable Angular components.
- **Player Section:** Navigate to a dedicated players section.
- **Guild Creation:** Access a dedicated guild creation interface.
- **Character Factions:** Browse fictional RPG factions and their descriptions through data retrieved from an HTTP endpoint.
- **User Authentication:** Sign-in and sign-out functionality with authentication state management.
- **Protected Routes:** Restrict access to selected application routes using Angular route guards.
- **Dynamic Navigation:** Display navigation options based on the user's authentication state.
- **Form Validation:** Validate required character information before allowing character creation.
- **Responsive Interface:** Use custom styling and layouts to provide an immersive RPG-themed experience.

## Technologies Used

### Frontend

- **Angular 18** – Frontend framework used to develop the application.
- **TypeScript** – Provides structured and strongly typed application development.
- **HTML5** – Defines the application's content and structure.
- **CSS3** – Handles custom styling, layouts, and visual presentation.
- **Angular Router** – Manages client-side navigation and protected routes.
- **Angular Forms** – Handles form input, validation, and data binding.
- **RxJS** – Manages reactive authentication state and asynchronous operations.
- **ngx-cookie-service** – Handles browser cookie operations.

### Backend

- **Node.js** – JavaScript runtime used to build the faction HTTP service.
- **Node.js HTTP Module** – Creates an HTTP server and handles incoming requests.
- **JSON** – Provides a structured format for transferring faction data between the frontend and backend.

### Development Tools

- **Angular CLI** – Application scaffolding, development, and build tooling.
- **Git & GitHub** – Version control and source code management.
- **Karma & Jasmine** – Frontend unit testing tools.
- **TypeScript** – Application logic and type definitions.

## Application Architecture

The project follows a component-based frontend architecture with a separate lightweight HTTP service.

### Frontend Structure

The Angular application is organized into standalone components and services.

```text
rpg-character-builder/
│
├── public/                      # Public static resources
│
├── src/
│   ├── app/
│   │   ├── home/                 # Home page component
│   │   ├── players/              # Players component
│   │   ├── signin/               # Sign-in component
│   │   ├── create-character/     # Character creation component
│   │   ├── character-display/    # Character display component
│   │   ├── create-guild/         # Guild creation component
│   │   ├── character-faction/    # Faction listing component
│   │   ├── auth.guard.ts         # Route protection
│   │   ├── auth.service.ts       # Authentication state management
│   │   ├── app.routes.ts         # Application routing
│   │   └── app.component.ts      # Root application component
│   │
│   ├── index.html               # Main HTML entry point
│   ├── main.ts                  # Angular application bootstrap
│   └── styles.css               # Global styles
│
├── character-factions.js        # Node.js faction HTTP service
├── angular.json                 # Angular workspace configuration
├── package.json                 # Project dependencies and scripts
├── package-lock.json            # Dependency lock file
├── tsconfig.json                # TypeScript configuration
└── README.md                    # Project documentation
```

## API Integration

The project includes a lightweight Node.js HTTP service that provides character faction information to the Angular frontend.

### Character Factions Endpoint

**HTTP Method:** `GET`

**Endpoint:**

```text
http://localhost:3000/api/character-factions
```

The endpoint returns a JSON array containing fictional character factions and their descriptions.

Example response:

```json
[
  {
    "name": "The Iron Brotherhood",
    "description": "A faction of brave and honorable warriors."
  },
  {
    "name": "The Arcane Order",
    "description": "A faction of powerful mages."
  }
]
```

The Angular Character Faction component uses Angular's HttpClient to retrieve the faction data and dynamically render the results.

The HTTP service also handles response status codes, JSON content types, and CORS headers.

## Getting Started

Follow the instructions below to run the application locally.

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/)
- [Angular CLI](https://angular.dev/tools/cli)
- [Git](https://git-scm.com/)

### 1. Clone the Repository

```bash
git clone https://github.com/CODA29/rpg-character-builder.git
```

Navigate into the project directory:

```bash
cd rpg-character-builder
```

### 2. Install Dependencies

Install the required project dependencies:

```bash
npm install
```

### 3. Start the Node.js HTTP Service

Open a terminal from the project root directory and run:

```bash
node character-factions.js
```

The server will start on port `3000`.

You should see:

```text
Server is listening on port 3000
```

The faction API will be available at:

```text
http://localhost:3000/api/character-factions
```

Keep this terminal running while using the application.

### 4. Start the Angular Application

Open a second terminal from the project root directory and run:

```bash
npm start
```

The Angular development server will start at:

```text
http://localhost:4200/
```

Open the URL in your browser to access RPG Character Builder.

## Available Commands

| Command | Description |
|---|---|
| `npm install` | Installs project dependencies. |
| `npm start` | Starts the Angular development server. |
| `npm run build` | Generates a production build. |
| `npm run watch` | Builds the application and watches for changes. |
| `npm test` | Runs frontend unit tests. |
| `node character-factions.js` | Starts the Node.js faction HTTP service. |

## Authentication

The application includes a basic sign-in and sign-out workflow.

Authentication functionality is managed through an Angular service that:

- Maintains authentication state using RxJS BehaviorSubject.
- Validates sign-in credentials against predefined demonstration users.
- Stores the signed-in user's email in a browser cookie.
- Updates the application navigation based on authentication state.
- Uses an Angular route guard to restrict access to selected routes.

**Note:** The current authentication implementation is intended for demonstration purposes. It uses predefined credentials on the frontend rather than a production authentication backend. It should not be used to protect real user accounts or sensitive information.

## Testing

The Angular application is configured with Jasmine and Karma for frontend unit testing.

Run the test suite using:

```bash
npm test
```

The project also includes automated checks within the standalone faction service to verify:

- Successful faction data retrieval.
- Correct HTTP response headers.
- JSON response content type.
- Appropriate handling of nonexistent routes.

## Build

To generate a production build of the Angular application, run:

```bash
npm run build
```

The compiled application files will be generated in the `dist/` directory.

## Future Improvements

Potential enhancements for future development include:

- Integrating a persistent database for character and guild information.
- Implementing a dedicated backend authentication system.
- Adding character editing and deletion functionality.
- Expanding character customization with additional classes, abilities, and attributes.
- Developing more advanced guild and player management functionality.
- Improving API architecture and backend error handling.
- Expanding automated frontend and backend test coverage.

## Author

**Dagmawi Megra**

- GitHub: [@CODA29](https://github.com/CODA29)

## License

This project is maintained as a personal software development project. Please contact the author before redistributing or reusing substantial portions of the source code.
