```
src/
├── assets/               # Images, sounds, fonts
│   ├── icons/
│   ├── sprites/
│   └── sounds/
│
├── components/           # UI components
│   ├── common/           # General: buttons, modals, cards, etc.
│   ├── task/             # Task list, task form
│   ├── game/             # Avatar, map, XP, notifications
│   └── layout/           # Header, Sidebar, Footer
│
├── features/             # Game/app features (logically separated)
│   ├── tasks/            # Task handling
│   ├── gamification/     # XP, levels, rewards
│   └── humor/            # Funny comments, text generation
│
├── stores/               # Zustand / Redux (global app state)
│   └── taskStore.ts
│   └── gameStore.ts
│
├── utils/                # Helper functions (e.g. date formatting)
│   └── humor.ts
│   └── date.ts
│
├── hooks/                # Custom hooks
│   └── useTasks.ts
│   └── useGame.ts
│
├── pages/                # Views (e.g. day screen, map, settings)
│   ├── Dashboard.tsx
│   ├── GameMap.tsx
│   └── Settings.tsx
│
├── App.tsx               # Main application
├── main.tsx              # Entry point
└── index.css             # Global styles (can be moved to styles/)
```