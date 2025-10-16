# Full-Stack Blog Platform

A modern, full-featured blogging platform built with the MERN stack (MongoDB, Express, React, Node.js). It includes user authentication, post management, comments, likes, and user profiles — all with a fully responsive design.

## Objective

Develop a production-ready blogging platform that demonstrates strong full-stack web development skills, RESTful API design, secure authentication and authorisation, and modern front-end practices.

## Project Goals

- Implement secure user authentication and authorisation using JWT  
- Create a robust RESTful API with proper error handling and validation  
- Design and build an intuitive, responsive user interface  
- Demonstrate sound database modelling and relationships  
- Implement full CRUD operations for posts, comments, and profiles  
- Build reusable React components following best practices  
- Maintain proper separation of concerns between the front-end and back-end  

## Features Overview

### User Management
- User registration with email validation  
- Secure login/logout with JWT tokens  
- Password hashing using bcrypt  
- Manage user profiles (view and edit details)  
- Profile pictures and bios  

### Post Management
- Create, read, update, and delete blog posts  
- Rich text editor for writing content  
- Categories and tags for posts  
- Draft and publish functionality  
- Paginated post listings  
- Filter posts by author or category  

### Engagement Features
- Comment on posts (supports nested replies)  
- Like or unlike posts and comments  
- Real-time updates for likes and comments  
- User activity tracking  

### UI/UX Features
- Fully responsive layout (mobile, tablet, desktop)  
- Dark and light mode toggle  
- Loading states and error handling  
- Toast notifications for user actions  
- Smooth transitions and subtle animations  

## Technology Stack

### Front-End
- **React** (v18+) – UI library  
- **React Router** (v6) – Client-side routing  
- **Axios** – HTTP client  
- **Tailwind CSS** – Utility-first CSS framework  
- **React Hook Form** – Form management  
- **React Quill** – Rich text editor  
- **React Hot Toast** – User notifications  

### Back-End
- **Node.js** – Runtime environment  
- **Express.js** – Web framework  
- **MongoDB** – NoSQL database  
- **Mongoose** – ODM for MongoDB  
- **JWT** – Token-based authentication  
- **bcryptjs** – Password hashing  
- **express-validator** – Input validation  
- **multer** – File upload handling  
- **cors** – Cross-origin resource sharing  

### Development Tools
- **nodemon** – Auto-restart server  
- **dotenv** – Environment variable management  
- **ESLint** – Code linting  
- **Prettier** – Code formatting  

## Endpoints Overview

### Authentication Routes (`/api/auth`)
| Method | Endpoint | Description | Auth Required |
|--------|-----------|-------------|----------------|
| POST | `/register` | Register a new user | No |
| POST | `/login` | Log in a user | No |
| POST | `/logout` | Log out a user | Yes |
| GET | `/me` | Get the current user | Yes |

### User Routes (`/api/users`)
| Method | Endpoint | Description | Auth Required |
|--------|-----------|-------------|----------------|
| GET | `/:id` | Get user profile | No |
| PUT | `/:id` | Update user profile | Yes (own profile) |
| PUT | `/:id/avatar` | Upload profile picture | Yes (own profile) |
| GET | `/:id/posts` | Get a user’s posts | No |

### Post Routes (`/api/posts`)
| Method | Endpoint | Description | Auth Required |
|--------|-----------|-------------|----------------|
| GET | `/` | Get all posts (paginated) | No |
| GET | `/:id` | Get a single post | No |
| POST | `/` | Create a new post | Yes |
| PUT | `/:id` | Update a post | Yes (author only) |
| DELETE | `/:id` | Delete a post | Yes (author only) |
| POST | `/:id/like` | Like or unlike a post | Yes |

### Comment Routes (`/api/comments`)
| Method | Endpoint | Description | Auth Required |
|--------|-----------|-------------|----------------|
| GET | `/post/:postId` | Get comments for a post | No |
| POST | `/` | Create a comment | Yes |
| PUT | `/:id` | Update a comment | Yes (author only) |
| DELETE | `/:id` | Delete a comment | Yes (author only) |
| POST | `/:id/like` | Like or unlike a comment | Yes |

## Installation and Setup

### Prerequisites
- Node.js (v16 or higher)  
- MongoDB (local or Atlas)  
- npm or yarn  

### Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# Configure your .env file
npm run dev
