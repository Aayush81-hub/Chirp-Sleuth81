## Description  
Chirp Sleuth is a modern web application designed to identify bird species from images. Users can either upload a photo or use their device's camera for a live feed analysis. The application leverages artificial intelligence to not only identify the bird's species but also provide interesting details and count the number of birds present in the image.  
### Core Features  
*   **AI-Powered Bird Identification:** Utilizes Google's Gemini model to analyze images and provide the common name, scientific name, and confidence level of the identified bird.
*   **Image Upload:** Users can upload an image file (PNG, JPG, etc.) for analysis.
*   **Live Camera Analysis:** A real-time camera feed that automatically scans for birds every few seconds and displays the results without manual intervention.
*   **Detection History:** All successful bird detections are saved to the user's local browser storage, creating a personal collection of identified birds.
*   **Rich User Interface:** A premium, dark-themed UI with custom fonts, gradient hover effects, and smooth animations for an engaging user experience.
### Technology Stack
*   **Framework:** [Next.js](https://nextjs.org/) (with React and TypeScript) - Provides a robust foundation for building server-rendered and static web applications with a great developer experience.
*   **Styling:** [Tailwind CSS](https://tailwindcss.com/) and [ShadCN UI](https://ui.shadcn.com/) - Used for creating a responsive, modern, and highly customizable user interface with pre-built components.
*   **Generative AI:** [Genkit](https://firebase.google.com/docs/genkit) with Google's Gemini 1.5 Flash model - Powers the core image analysis and bird identification feature. Genkit provides the framework to define and run the AI flow, while Gemini performs the complex visual analysis.
*   **State Management:** React Hooks (`useState`, `useEffect`, `useContext`) and custom hooks (`useDetectionHistory`) are used to manage the application's state, including UI state and detection history.
*   **Client-Side Storage:** The browser's `localStorage` API is used to persist the user's detection history, making the data available across sessions without requiring a backend database.
