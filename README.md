# React + Vite with Mongoose Backend

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules, plus a Node.js backend with Mongoose for MongoDB operations.

## Setup

1. Install dependencies: `npm install`
2. Set up your MongoDB Atlas URI in `.env` file: `MONGO_URI='your_mongodb_atlas_uri_here'`
3. Run the backend server: `npm run server`
4. Run the React app: `npm run dev`

## Backend API Endpoints

- `GET /create-person`: Create and save a sample person
- `POST /create-many`: Create multiple people (send JSON array in body)
- `GET /find-by-name/:name`: Find people by name
- `GET /find-one-by-food/:food`: Find one person by favorite food
- `GET /find-by-id/:id`: Find person by ID
- `PUT /update-favorites/:id`: Add hamburger to favorites
- `PUT /update-age/:name`: Update age to 20
- `DELETE /remove-by-id/:id`: Remove person by ID
- `DELETE /remove-mary`: Remove all people named Mary
- `GET /query-chain`: Find people who like burritos, sorted by name, limited to 2, hiding age

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
