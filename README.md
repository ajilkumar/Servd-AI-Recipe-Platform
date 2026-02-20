<div align="center">

# 🍳 Servd - AI Recipe Platform

An intelligent, AI-driven culinary companion that simplifies meal planning, pantry management, and recipe discovery. Built with a modern full-stack architecture, this platform leverages Google's Gemini AI to transform your cooking experience.

[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![Strapi](https://img.shields.io/badge/Strapi-2F2E8B?style=for-the-badge&logo=strapi&logoColor=white)](https://strapi.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![NeonDB](https://img.shields.io/badge/NeonDB-00E599?style=for-the-badge&logo=neon&logoColor=black)](https://neon.tech/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Clerk](https://img.shields.io/badge/Clerk-6C47FF?style=for-the-badge&logo=clerk&logoColor=white)](https://clerk.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Arcjet](https://img.shields.io/badge/Arcjet-000000?style=for-the-badge&logo=arcjet&logoColor=white)](https://arcjet.com/)

---

</div>

## ✨ Key Features

-   🤖 **AI Recipe Generation**: Instantly generate creative recipes based on your available ingredients or specific cravings using **Google Gemini AI**.
-   📦 **Smart Pantry Management**: Keep track of your ingredients in real-time. Add items manually or manage your kitchen inventory effortlessly.
-   🌍 **Global Cuisine Exploration**: Discover recipes from around the world, filtered by categories and dietary preferences.
-   📄 **PDF Export**: Save and print your favorite recipes in a clean, professional PDF format for easy cooking.
-   🛡️ **Advanced Security**: Integrated with **Arcjet** for rate limiting and bot protection, ensuring a secure and reliable experience.
-   🔐 **Secure Authentication**: Seamless user onboarding and profile management powered by **Clerk**.

---

## 📂 Project Structure

The project is organized into a monorepo structure with separate frontend and backend services:

```bash
.
├── backend/                # Strapi CMS & PostgreSQL Database logic
│   ├── config/             # Strapi configuration files
│   ├── database/           # Database migrations and seeds
│   ├── src/                # Content-types, controllers, and services
│   └── package.json        # Backend dependencies
├── frontend/               # Next.js Application
│   ├── actions/            # Server actions for business logic
│   ├── app/                # Next.js App Router (pages and layouts)
│   ├── components/         # Reusable Shadcn/UI components
│   ├── hooks/              # Custom React hooks
│   ├── lib/                # Utility functions and library configs
│   └── package.json        # Frontend dependencies
└── README.md               # Main project documentation
```

---

## 🛠️ Getting Started

### Prerequisites

-   **Node.js**: version 20.x or higher
-   **npm**: version 6.x or higher
-   **PostgreSQL**: A running instance for the backend
-   **API Keys**:
    -   Google Gemini API Key
    -   Clerk Publishable & Secret Keys
    -   Arcjet Key

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/ajilkumar/Servd-AI-Recipe-Platform.git
    cd Servd-AI-Recipe-Platform
    ```

2.  **Setup the Backend:**
    ```bash
    cd backend
    npm install
    # Create a .env file based on .env.example
    npm run develop
    ```

3.  **Setup the Frontend:**
    ```bash
    cd ../frontend
    npm install
    # Create a .env file based on .env.example
    npm run dev
    ```

---

## 🔐 Environment Variables

Ensure you have the following environment variables configured:

### Frontend (`/frontend/.env`)
- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`
- `CLERK_SECRET_KEY`
- `GEMINI_API_KEY`
- `ARCJET_KEY`

### Backend (`/backend/.env`)
- `DATABASE_CLIENT`
- `DATABASE_HOST`
- `DATABASE_PORT`
- `DATABASE_NAME`
- `DATABASE_USERNAME`
- `DATABASE_PASSWORD`

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 👤 Author

**Ajil Kumar**
- GitHub: [@ajilkumar](https://github.com/ajilkumar)
- Repository: [Servd-AI-Recipe-Platform](https://github.com/ajilkumar/Servd-AI-Recipe-Platform)
