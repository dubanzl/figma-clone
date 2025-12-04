# Figma Clone

A minimalist Figma clone built with Next.js, Fabric.js, and Liveblocks for real-time collaborative design editing.

## Tech Stack

- **Next.js 14** - React framework
- **Fabric.js** - Canvas manipulation library
- **Liveblocks** - Real-time collaboration
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **Radix UI** - UI components

## Setup

1. Install dependencies:
```bash
npm install
```

2. Create `.env.local` file:
```env
NEXT_PUBLIC_LIVEBLOCKS_PUBLIC_KEY=your_liveblocks_public_key
```

3. Run development server:
```bash
npm run dev
```

## Key Features

- **Real-time Collaboration** - Multiple users can edit simultaneously with live cursors
- **Shape Tools** - Rectangle, Circle, Triangle, Line, Free Drawing
- **Text Editing** - Add and edit text with font customization
- **Image Upload** - Upload and place images on canvas
- **Comments** - Add comments and threads for collaboration
- **Undo/Redo** - History management (⌘+Z / ⌘+Y)
- **Export** - Export canvas as PDF or image
- **Shape Properties** - Edit dimensions, colors, fonts, alignment

## Project Structure

- `app/` - Next.js app router pages and layout
- `components/` - React components (UI, canvas, comments, cursors)
- `lib/` - Canvas utilities, shape handlers, key events
- `liveblocks.config.ts` - Liveblocks configuration
- `types/` - TypeScript type definitions

## Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
