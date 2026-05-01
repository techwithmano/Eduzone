**GitHub Description:**  
A modern educational platform built with Next.js and Firebase, featuring secure data validation and a scalable cloud-based architecture.

---

# 📚 EduZone

## 📖 Overview
EduZone is a robust, full-stack educational platform engineered to facilitate modern learning and community engagement. Built with performance and scalability in mind, the application offers educators and students a seamless digital environment to manage courses, track progress, and interact. Leveraging a Next.js frontend and a Firebase backend, EduZone provides a highly responsive and secure user experience, helping to digitize and streamline the learning process.

## ✨ Key Features
* **Interactive Learning Dashboard:** A centralized hub for users to track their educational milestones and activities.
* **Robust Data Validation:** Implements Zod and React Hook Form for secure, error-free data entry and form submissions.
* **Real-Time Data Syncing:** Powered by Firebase for instantaneous data updates and reliable cloud storage.
* **Modern UI Components:** Built using Radix UI and Tailwind CSS for a highly accessible, responsive, and aesthetically pleasing interface.
* **Accessible & Responsive:** Fully optimized for all screen sizes, ensuring a consistent experience across desktop and mobile devices.

## 💻 Tech Stack
* **Frontend:** Next.js 14, React 18, TypeScript
* **Styling & Components:** Tailwind CSS, Radix UI, lucide-react
* **Backend & Database:** Firebase
* **Forms & Validation:** React Hook Form, Zod
* **Utilities:** clsx, tailwind-merge, date-fns

## 🚀 Getting Started

Follow these steps to set up and run EduZone locally:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/techwithmano/eduzone.git
   cd eduzone
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   Create a `.env.local` file in the root directory and add your Firebase credentials:
   ```env
   NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
   NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_auth_domain
   NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
   # Add any other required Firebase config keys
   ```

4. **Run the development server:**
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser to view the application.
