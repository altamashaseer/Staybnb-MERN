# Staybnb-MERN 🏡

A feature-rich, full-stack Airbnb clone built using the MERN stack (MongoDB, Express.js, React, Node.js) with Tailwind CSS for styling and AWS S3 for image storage.

## ✨ Features

*   **User Authentication**: Secure user registration and login system using JWT and bcrypt for password hashing.
*   **Place Management (CRUD)**: Authenticated users can create, read, update, and delete their property listings.
*   **Dynamic Image Uploads**:
    *   Upload photos from the local machine.
    *   Import photos directly via image links.
    *   Seamless integration with **AWS S3** for robust and scalable cloud storage.
*   **Booking System**: Users can book available places for specific dates.
*   **Personalized User Dashboard**: View and manage personal profile, listings, and bookings.
*   **Responsive Design**: A clean and modern UI built with Tailwind CSS, ensuring a great experience on all devices.
*   **Search and Discovery**: Browse all available listings on the homepage.

## 🛠️ Tech Stack

### Frontend

*   **React**: A JavaScript library for building user interfaces.
*   **Vite**: Next-generation frontend tooling for a faster and leaner development experience.
*   **React Router**: For declarative routing in the React application.
*   **Tailwind CSS**: A utility-first CSS framework for rapid UI development.
*   **Axios**: Promise-based HTTP client for making API requests.
*   **date-fns**: For easy and robust date manipulation.

### Backend

*   **Node.js**: A JavaScript runtime built on Chrome's V8 JavaScript engine.
*   **Express.js**: A minimal and flexible Node.js web application framework.
*   **MongoDB**: A NoSQL database for storing application data.
*   **Mongoose**: An elegant MongoDB object modeling tool for Node.js.
*   **JSON Web Tokens (JWT)**: For securing API endpoints and authenticating users.
*   **AWS S3**: For storing all user-uploaded images.
*   **Multer**: Middleware for handling `multipart/form-data`, used for file uploads.

## 🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

*   Node.js (v16 or later)
*   `npm` or `yarn`
*   MongoDB instance (local or cloud-based like MongoDB Atlas)
*   An AWS account and an S3 bucket with public read access configured.

### Installation

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/your-username/Staybnb-MERN.git
    cd Staybnb-MERN
    ```

2.  **Setup the Backend (API):**
    *   Navigate to the `api` directory:
        ```sh
        cd api
        ```
    *   Install dependencies:
        ```sh
        npm install
        # or
        yarn install
        ```
    *   Create a `.env` file in the `api` directory and add the following environment variables. You can use the `api/.env.example` file as a template.
        ```env
        MONGO_URL=your_mongodb_connection_string
        JWT_SECRET=your-super-secret-jwt-key
        CLIENT_URL=http://127.0.0.1:5173
        S3_ACCESS_KEY=your_aws_s3_access_key
        S3_SECRET_ACCESS_KEY=your_aws_s3_secret_access_key
        S3_BUCKET_NAME=your_s3_bucket_name
        ```
    *   Start the backend server:
        ```sh
        node index.js
        ```
        The server will be running on `http://localhost:4000`.

3.  **Setup the Frontend (Client):**
    *   Open a new terminal and navigate to the `client` directory:
        ```sh
        cd client
        ```
    *   Install dependencies:
        ```sh
        npm install
        # or
        yarn install
        ```
    *   The client is configured to connect to the backend at `http://localhost:4000`.
    *   Start the frontend development server:
        ```sh
        npm run dev
        # or
        yarn dev
        ```
        The application will be accessible at `http://127.0.0.1:5173` (or the port specified by Vite).

## 📄 License

Distributed under the MIT License. (It's recommended to add a `LICENSE` file to your project root).

