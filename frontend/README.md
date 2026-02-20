<div align="center">

# 🍳 AI Recipe Platform

An intelligent, AI-driven culinary companion that simplifies meal planning, pantry management, and recipe discovery. Built with the latest web technologies, this platform leverages the power of Google's Gemini AI to transform your cooking experience.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Strapi](https://img.shields.io/badge/Strapi-2F2E8B?style=for-the-badge&logo=strapi&logoColor=white)
![NeonDB](https://img.shields.io/badge/NeonDB-00E599?style=for-the-badge&logo=neon&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Clerk](https://img.shields.io/badge/Clerk-6C47FF?style=for-the-badge&logo=clerk&logoColor=white)
![Google Gemini AI](https://img.shields.io/badge/Google%20Gemini%20AI-4285F4?style=for-the-badge&logo=google-gemini&logoColor=white)
![Arcjet](https://img.shields.io/badge/Arcjet-000000?style=for-the-badge&logo=arcjet&logoColor=white)
![Shadcn/UI](https://img.shields.io/badge/Shadcn/UI-000000?style=for-the-badge&logo=shadcnui&logoColor=white)
![Lucide React](https://img.shields.io/badge/Lucide_React-FFB11B?style=for-the-badge&logo=lucide&logoColor=white)

</div>

---

## ✨ Key Features

-   🤖 **AI Recipe Generation**: Instantly generate creative recipes based on your available ingredients or specific cravings using Google Gemini AI.
-   📦 **Smart Pantry Management**: Keep track of your ingredients in real-time. Scan receipts or add items manually to stay organized.
-   🌍 **Global Cuisine Exploration**: Discover recipes from around the world, filtered by Category, Cuisine, or specific dietary needs.
-   📄 **PDF Export**: Save and print your favorite recipes in a clean, professional PDF format.
-   🛡️ **Advanced Security**: Protected by Arcjet for rate limiting and bot protection, ensuring a secure and reliable experience.
-   🔐 **Secure Authentication**: Seamless user sign-in and profile management powered by Clerk.

---

## 📂 Project Structure

```bash
├── actions/             # Server actions for recipe and pantry logic
├── app/                 # Next.js App Router (pages and layouts)
│   ├── (auth)/          # Authentication routes (Clerk)
│   ├── (main)/          # Main application features (recipes, pantry, dashboard)
│   └── globals.css      # Global styles and Tailwind directives
├── components/          # Reusable UI components (Shadcn/UI)
├── hooks/               # Custom React hooks (useFetch, etc.)
├── lib/                 # Utility functions and library configs (Arcjet, Prisma)
├── public/              # Static assets (images, icons)
└── package.json         # Project dependencies and scripts
```

---

## 🛠️ Getting Started

### Prerequisites

-   Node.js 18+ installed
-   A Google Gemini AI API Key
-   A Clerk Account for Authentication
-   An Arcjet Account for security features

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/ajilkumar/Servd-AI-Recipe-Platform.git
    cd Servd-AI-Recipe-Platform/frontend
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Environment Variables:**
    Create a `.env` file in the root directory and add the following keys:
    ```env
    NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_pub_key
    CLERK_SECRET_KEY=your_clerk_secret_key
    GEMINI_API_KEY=your_gemini_api_key
    ARCJET_KEY=your_arcjet_key
    # Add other necessary database or service URLs here
    ```

4.  **Run the development server:**
    ```bash
    npm run dev
    ```
    Open [http://localhost:3000](http://localhost:3000) to see the application in action!

---

## 📄 License

This project is licensed under the MIT License.

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

## ❤️ Acknowledgements

-   [Next.js documentation](https://nextjs.org/docs)
-   [Clerk Authentication](https://clerk.com/)
-   [Google Gemini AI](https://ai.google.dev/)
-   [Arcjet Security](https://arcjet.com/)
