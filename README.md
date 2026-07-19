# UniGigs - Campus Freelance Marketplace

UniGigs is a platform designed to connect students on campus, allowing them to trade skills, offer services, and build their portfolios. Whether you need a tutor, a photographer, or a designer, or you want to earn money by offering your own skills, UniGigs is the place to be.

## Features

-   **Browse Services**: Find gigs in categories like Tutoring, Design, Photography, and Programming.
-   **User Profiles**: View seller profiles with their bio, skills, rating, and active gigs.
-   **Editable Profile**: Logged-in users can update their personal information, including name, bio, location, and skills.
-   **Post a Gig**: Students can easily list their services to the marketplace.
-   **Responsive Design**: Built with a mobile-first approach using Tailwind CSS.

## Tech Stack

-   **Frontend**: React (Vite)
-   **Styling**: Tailwind CSS, `clsx`, `tailwind-merge`
-   **Icons**: Lucide React
-   **Routing**: React Router DOM
-   **State Management**: React Context API (`AuthContext`)

## Getting Started

### Prerequisites

-   Node.js (v14 or higher recommended)
-   npm or yarn

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/yourusername/unigigs.git
    cd unigigs
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

3.  Start the development server:
    ```bash
    npm run dev
    ```

4.  Open your browser and navigate to `http://localhost:5173`.

## Project Structure

```
src/
├── components/     # Reusable UI components (Button, Navbar, GigCard, etc.)
├── lib/           # Utilities and contexts (auth.jsx)
├── pages/         # Page components (Home, Marketplace, Profile, etc.)
├── App.jsx        # Main application component with routing
└── main.jsx       # Entry point
```

## How It Works

1.  **Search**: Buyers can search for the services they need.
2.  **Connect**: Chat with sellers to discuss details.
3.  **Hire**: Securely hire a student for the job.
4.  **Earn**: Sellers complete the work and get paid.

Visit the `/how-it-works` page in the application for a more detailed guide.
