# Mwandege Boys Secondary School Website

This is the clone website for **Mwandege Boys Secondary School**, built with [Next.js](https://nextjs.org). The site provides information about admissions, academic programs, achievements, and gallery content.

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

### Installation

1. Install dependencies:

```bash
npm install
```

2. Set up environment variables by creating a `.env` file in the root directory:

```env
NEXT_PUBLIC_WEB3FORMS_ACCESS_KEY=your_web3forms_access_key_here
```

### Obtaining a Web3Forms Access Key

The website uses **Web3Forms** for handling contact and application form submissions. To get your access key:

1. Visit [web3forms.com](https://web3forms.com)
2. Sign up for a free account
3. Create a new form or select your form
4. Copy your **Access Key** from the form settings
5. Paste it into your `.env` file as shown above

### Running the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the website.

### Build for Production

```bash
npm run build
npm start
```

## Project Structure

- `app/` - Main application directory with pages and components
  - `components/` - Reusable React components
    - `forms/` - ContactForm and ApplyForm components (using Web3Forms)
  - `data/` - Static data (gallery images, etc.)
  - Pages for different sections (about, academic, achievements, admission, contact, gallery)

## Features

- Responsive design optimized for mobile and desktop
- Contact form for inquiries
- Student application form for admissions
- Gallery showcase of school activities and achievements
- SEO optimized with dynamic sitemap and robots.txt

## Form Handling

The website includes two forms that send submissions via Web3Forms:

- **Contact Form** - For general inquiries
- **Application Form** - For student admission applications

Both forms validate input on the client-side and submit to Web3Forms API for email delivery.

## Deployment

The easiest way to deploy this app is on [Vercel](https://vercel.com):

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add the `NEXT_PUBLIC_WEB3FORMS_ACCESS_KEY` environment variable in Vercel settings
4. Deploy

Check out the [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
