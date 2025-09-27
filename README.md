# Cliply
*(This repo is just for project documentation.)*  
Live Link : https://cliply-kohl.vercel.app/

**Cliply** is an AI-powered media optimization and sharing platform.  
It helps users crop images contextually for different social media formats, compress videos efficiently without losing much of the quality, and showcase recent uploads on a public wall.  

---

## Features

- **Contextual Image Cropping**  
  Automatically detects the most important regions of an image and crops it into different aspect ratios (Instagram Post, Story, Twitter Banner, etc.) while keeping the focus intact.  

- **Smart Video Compression**  
  Compresses videos with minimal quality loss. Large files are reduced significantly while maintaining clarity (no blurry outputs).  

- **Public Showcase Wall**  
  After compression, videos are automatically displayed on a **Recent Uploads Wall**.  
  - Fully public: anyone can access it, even without an account.  
  - Promotes easy content sharing and discovery.  

- **User Authentication**  
  Core features (image cropping & video compression) are accessible only to logged-in users via Clerk authentication.  

---

## Tech Stack

- **Framework:** [Next.js](https://nextjs.org/) (App Router)  
- **Frontend:** React, TailwindCSS, DaisyUI  
- **Auth:** [Clerk](https://clerk.com/)  
- **Media Processing:** [Cloudinary AI](https://cloudinary.com/)  
- **Database:** [NeonDB (Postgres)](https://neon.tech/)  
- **ORM:** Prisma  
- **Deployment:** [Vercel](https://vercel.com/)  

---

## 🚀 Deployment

Cliply is live and deployed on **Vercel**.  
Live Link :  https://cliply-kohl.vercel.app/

---


## 📖 About

This project was built to explore:  
- Media optimization with AI 
- To explore Cloudinary Ai 
- Full-stack app development with Next.js  
- Authentication and public content sharing  
- Practical use of Cloudinary, Prisma, and NeonDB  

---

## 🔑 Access

- Users **must sign in** to use the app’s features.  
- Public showcase wall is accessible to **everyone**, no login required.  
---
## Future Improvements

- **Public & Private Video Option:** Allow users to choose whether their uploaded videos appear on the public showcase.  
- **Video Deletion:** Users can remove their videos from the public showcase.  
- **Expanded AI Features & Premium Access:** Add more AI-based media editing tools with a payment gateway for premium features.  

---