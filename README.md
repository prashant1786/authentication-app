# Authentication App

A modern, responsive React-based frontend application for user authentication, built with Vite. This application provides a clean and intuitive interface for user registration, login, and profile management, integrating with the FreeAPI authentication service.

## Features

- **User Registration**: Create new accounts with username, email, and password
- **User Login**: Secure authentication with JWT tokens
- **Profile Management**: View user information and account details
- **Automatic Session Management**: Persistent login state with localStorage
- **Responsive Design**: Mobile-friendly interface with modern CSS
- **Error Handling**: Comprehensive error messages and loading states
- **Logout Functionality**: Secure session termination

## Technology Stack

- **Frontend Framework**: React 19.2.5
- **Build Tool**: Vite 8.0.10
- **Styling**: Custom CSS with modern design principles
- **API Integration**: RESTful API calls to FreeAPI service
- **State Management**: React hooks (useState, useEffect)
- **Linting**: ESLint with React-specific rules

## Prerequisites

- Node.js (version 16 or higher)
- npm or yarn package manager

## Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd authentication
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open your browser and navigate to `http://localhost:5173`

## Available Scripts

- `npm run dev` - Start the development server with hot reload
- `npm run build` - Build the application for production
- `npm run preview` - Preview the production build locally
- `npm run lint` - Run ESLint to check for code issues

## Project Structure

```
authentication/
├── public/
│   ├── favicon.svg          # Application favicon
│   └── icons.svg            # Icon assets
├── src/
│   ├── App.css              # Main application styles
│   ├── App.jsx              # Main application component
│   ├── index.css            # Global styles and CSS reset
│   └── main.jsx             # Application entry point
├── .gitignore               # Git ignore rules
├── eslint.config.js         # ESLint configuration
├── index.html               # HTML template
├── package.json             # Project dependencies and scripts
├── README.md                # Project documentation (this file)
└── vite.config.js           # Vite configuration
```

### File Descriptions

- **src/App.jsx**: Core application logic including authentication flows, API calls, and UI state management
- **src/App.css**: Styling for the authentication forms, profile view, and responsive layout
- **src/main.jsx**: React application bootstrap and root rendering
- **src/index.css**: Base styles, typography, and utility classes
- **vite.config.js**: Vite build configuration with React plugin
- **eslint.config.js**: Code quality rules and linting configuration

## API Integration

This application integrates with the FreeAPI authentication service at `https://api.freeapi.app/api/v1/users`. The following endpoints are used:

- `POST /register` - User registration
- `POST /login` - User authentication
- `GET /current-user` - Fetch authenticated user details
- `POST /logout` - Session termination

## Database Schema (ER Diagram)

The backend uses the following User entity structure:

```mermaid
erDiagram
    User {
        string username PK
        string email
        string password
        string role
        datetime createdAt
        datetime updatedAt
    }
```

### Entity Description

- **username**: Unique identifier for the user (primary key)
- **email**: User's email address
- **password**: Hashed password for authentication
- **role**: User role (e.g., USER, ADMIN)
- **createdAt**: Account creation timestamp
- **updatedAt**: Last account update timestamp

## Authentication Flow

1. **Registration**: Users provide username, email, and password to create an account
2. **Login**: Users authenticate with username and password, receiving a JWT token
3. **Session Persistence**: Token is stored in localStorage for automatic login on page refresh
4. **Profile Access**: Authenticated users can view their profile information
5. **Logout**: Clears the token and redirects to login view

## Styling and UI

The application features a modern, minimalist design with:

- Clean typography and spacing
- Responsive grid layout
- Subtle animations and transitions
- Accessible form controls
- Consistent color scheme and branding

## Error Handling

- Network errors are caught and displayed to users
- Form validation prevents invalid submissions
- Loading states provide feedback during API calls
- Automatic message dismissal after 4 seconds

## Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile browsers (iOS Safari, Chrome Mobile)
- Requires JavaScript enabled

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run linting: `npm run lint`
5. Test your changes
6. Submit a pull request

## License

This project is licensed under the MIT License.
