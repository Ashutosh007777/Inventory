# Inventory Pro - Product Entry System

A premium, React-based product management dashboard with real-time updates and a sleek dark-mode glassmorphism design.

## 🚀 Getting Started

Follow these instructions to get the project up and running on your local machine.

### Prerequisites

You need to have **Node.js** installed on your system.
- [Download Node.js](https://nodejs.org/) (LTS version recommended)

### Installation & Setup

1. **Clone or Extract the Project**
   Navigate to the project directory:
   ```bash
   cd react_2
   ```

2. **Install Dependencies**
   Run the following command to install all necessary packages (Vite, React, etc.):
   ```bash
   npm install
   ```

3. **Start the Development Server**
   Launch the app in your browser:
   ```bash
   npm run dev
   ```

4. **Access the App**
   Open your browser and go to:
   `http://localhost:5173`

---

## 🛠️ Tech Stack & Requirements

- **Frontend Framework**: [React](https://reactjs.org/) (Version 18+)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Styling**: Vanilla CSS3 (Custom Design System)
- **Runtime**: Node.js

### Key Dependencies
Listed in `package.json`:
- `react`: Core UI library
- `react-dom`: Browser rendering
- `vite`: Fast development server and build tool

---

## ✨ Features

- **Inventory Entry**: Enter product names and prices with instant validation.
- **Glassmorphism UI**: High-end aesthetic with blurred backgrounds and vibrant highlights.
- **Live State Management**: 
  - Dynamic ID generation for every product.
  - Automatic "Total Products" count updates.
- **Data Persistence (Session)**: Products stay in the table until you refresh or delete them.
- **Responsive Layout**: Works seamlessly across different screen sizes.

---

## 📝 Usage

1. Type the **Product Name** in the first field.
2. Enter the **Price** in the second field.
3. Click **Add Product** to update the inventory table and the total count.
4. Use the **Delete** button next to any item to remove it from the list instantly.
