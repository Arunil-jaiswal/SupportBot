# SupportBot

SupportBot is a complete B2B SaaS platform that enables businesses to effortlessly embed a customized AI customer support chatbot into their websites. Powered by Google's Gemini 2.5 Flash, the chatbot provides instant, accurate responses based strictly on the business's own knowledge base, ensuring zero hallucinations.

## Key Features

- **Plug-and-Play Embedding:** Businesses get a simple `<script>` tag to add to their website for instant live chat functionality.
- **Strict Knowledge Boundaries:** The AI is strictly prompted to only use the knowledge base (FAQs, refund policies, etc.) provided by the business in their dashboard.
- **B2B Authentication:** Secure access using ScaleKit for organizational login and session management.
- **Admin Dashboard:** An intuitive dashboard for business owners to update their brand name, support email, and custom knowledge base in real-time.

## Tech Stack

- **Frontend:** Next.js 16 (App Router), React 19, Tailwind CSS 4, Framer Motion
- **Backend/API:** Next.js API Routes
- **Database:** MongoDB (Mongoose)
- **AI Integration:** Google Generative AI SDK (`gemini-2.5-flash`)
- **Authentication:** ScaleKit SDK

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Arunil-jaiswal/SupportBot.git
   cd SupportBot
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   Create a `.env.local` file with the following:
   ```env
   NEXT_PUBLIC_APP_URL=http://localhost:3000
   MONGODB_URI=your_mongodb_connection_string
   GEMINI_API_KEY=your_google_gemini_api_key
   SCALEKIT_ENVIRONMENT_URL=your_scalekit_url
   SCALEKIT_CLIENT_ID=your_scalekit_client_id
   SCALEKIT_CLIENT_SECRET=your_scalekit_secret
   ```

4. **Run the Development Server**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

## License
MIT
