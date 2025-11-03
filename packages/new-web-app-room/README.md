# Photo Gallery App

A beautiful, responsive photo gallery application built with Next.js that displays placeholder images with modal viewing capabilities.

## Features

- **Responsive Grid Layout**: Clean, modern grid layout that adapts to different screen sizes
- **Modal Image Viewer**: Click any image to view it in full-screen modal
- **Navigation Controls**: Navigate between images using arrow buttons or keyboard
- **Placeholder Images**: Uses Picsum Photos service for beautiful placeholder images
- **Optimized Performance**: Uses Next.js Image component for optimized loading
- **Smooth Animations**: Hover effects and transitions for better user experience

## Getting Started

Run the development server:

```bash
pnpm dev
```

Open [http://localhost:8000](http://localhost:8000) with your browser to see the photo gallery.

## Project Structure

- `src/app/page.tsx` - Main photo gallery component
- `src/app/layout.tsx` - Root layout with metadata
- `src/app/globals.css` - Global styles and animations

## Technologies Used

- **Next.js 15** - React framework with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework
- **Picsum Photos** - Beautiful placeholder images
- **Next.js Image** - Optimized image loading

## Gallery Features

- **12 Placeholder Images**: Displays a grid of 12 random placeholder images
- **Modal Viewing**: Click any image to open it in a full-screen modal
- **Image Navigation**: Use arrow buttons to navigate between images in modal view
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Loading Optimization**: Images are lazy-loaded for better performance

## Customization

You can easily customize the gallery by:

- Changing the number of images in the `generatePlaceholderImages()` function
- Modifying the grid layout in the Tailwind classes
- Updating the image sources to use your own images
- Customizing the styling and animations

## Webview & CORS Configuration

This app is configured with **universal CORS** for maximum compatibility:

### 🌐 Simple Universal Access
- **All Routes & Assets**: Wildcard CORS allowing any origin, method, and headers
- **Webview Ready**: Configured for embedding in any container or iframe
- **Development Friendly**: Works across any port, domain, or subdomain

## Deploy on Cloudflare Pages

This app is configured for deployment on [Cloudflare Pages](https://pages.cloudflare.com/).

Check out the [Cloudflare Pages deployment documentation](https://developers.cloudflare.com/pages/framework-guides/deploy-a-nextjs-site/) for more details.

