# Design Guidelines: Unified AI Chat Interface

## Design Approach

**Selected Approach:** Design System + Reference-Based Hybrid

**Primary References:** ChatGPT's conversation interface, Linear's clean productivity aesthetic, Claude's minimalist chat UI

**Key Principle:** Create a focused, distraction-free environment that prioritizes conversation clarity and multi-model switching efficiency.

---

## Core Design Elements

### A. Color Palette

**Dark Mode (Primary):**
- Background: 222 47% 11% (deep slate)
- Surface: 222 47% 15% (elevated surfaces)
- Border: 217 10% 25% (subtle dividers)
- Text Primary: 210 40% 98% (high contrast)
- Text Secondary: 215 20% 65% (muted text)
- Accent Primary: 217 91% 60% (vivid blue for active states)
- Accent Hover: 217 91% 55%
- Success: 142 71% 45% (streaming indicator)
- Warning: 38 92% 50% (error states)

**Light Mode:**
- Background: 0 0% 100%
- Surface: 220 14% 96%
- Border: 220 13% 91%
- Text Primary: 222 47% 11%
- Text Secondary: 215 16% 47%
- Accent Primary: 217 91% 60%

### B. Typography

**Font Stack:**
- Primary: 'Inter' (Google Fonts) - UI elements, system text
- Mono: 'JetBrains Mono' - code blocks, technical content

**Hierarchy:**
- H1: text-2xl font-semibold (Model names, headers)
- H2: text-lg font-medium (Section titles)
- Body: text-base (Chat messages)
- Small: text-sm (Timestamps, metadata)
- Code: text-sm font-mono (Code snippets)

### C. Layout System

**Spacing Primitives:** Use Tailwind units of 2, 4, 6, 8, 12, 16
- Component padding: p-4, p-6
- Section gaps: gap-4, gap-6
- Container margins: m-4, m-8
- Message spacing: space-y-6

**Grid Structure:**
- Main container: max-w-screen-2xl mx-auto
- Sidebar: w-64 (model selector & history)
- Chat area: flex-1 with max-w-4xl for optimal reading
- Comparison mode: grid-cols-2 gap-6

### D. Component Library

**Navigation & Model Selection:**
- Top bar: Fixed header with model dropdown, settings icon
- Model tabs: Pill-style tabs with active state (bg-accent, rounded-full)
- Dropdown: Custom select with search, model icons/avatars

**Chat Interface:**
- Message bubbles: Distinct styling for user (right-aligned, bg-accent/20) vs AI (left-aligned, bg-surface)
- Input area: Fixed bottom bar, textarea with auto-expand (max 5 lines), send button
- Streaming indicator: Animated dots, success color
- Markdown rendering: Syntax-highlighted code blocks, proper heading hierarchy

**Conversation History:**
- Sidebar list: Compact cards showing conversation title, timestamp, model badge
- Active state: Border-l-4 border-accent
- Hover state: bg-surface/50 transition

**Comparison View:**
- Split screen: Two synchronized chat panels
- Model badges: Top-left corner of each panel with model color coding
- Unified input: Single input sends to both models simultaneously

**Utility Components:**
- Copy button: Icon button (opacity-0 group-hover:opacity-100) on message hover
- Loading states: Skeleton loaders for messages, pulsing animation
- Error alerts: Toast notifications, top-right corner
- Empty states: Centered icon + text for new conversations

### E. Visual Enhancements

**Model Differentiation:**
- DeepSeek: Purple accent (280 65% 60%)
- ChatGPT: Green accent (142 71% 45%)
- Claude: Orange accent (25 95% 53%)
- GLM: Blue accent (217 91% 60%)
- Grok: Red accent (0 84% 60%)

Use these as subtle border-left indicators on messages, not as primary backgrounds.

**Interactions:**
- Button states: Solid backgrounds with hover:brightness-110
- Focus rings: ring-2 ring-accent ring-offset-2 ring-offset-background
- Transitions: transition-all duration-200 ease-in-out
- Scroll behavior: smooth-scroll on conversation history

**Iconography:**
- Use Heroicons (outline for default, solid for active states)
- Model switching: ChevronDownIcon
- Actions: ClipboardIcon, TrashIcon, PencilIcon
- Navigation: Bars3Icon (menu), XMarkIcon (close)

### F. Specialized Features

**Code Blocks:**
- Background: bg-black/40 in dark mode, bg-gray-100 in light
- Language badge: Top-right corner, text-xs
- Copy button: Absolute positioned, top-2 right-2
- Line numbers: Optional, text-gray-500

**Markdown Support:**
- Bold/Italic: Proper font-weight and font-style
- Links: underline on hover, text-accent
- Lists: Proper indentation with gap-2
- Blockquotes: border-l-4 border-gray-400, pl-4, italic

**Real-time Streaming:**
- Cursor animation: Blinking caret during streaming
- Progressive reveal: Fade-in for new chunks
- Status indicator: Small badge showing "Generating..." with animated dots

---

## Images & Media

**No hero images required** - This is a utility application focused on functionality.

**UI Icons:** Model logos/avatars in model selector dropdown (40x40px, rounded)

**Empty States:** Simple illustration or icon for "No conversations yet" (centered, grayscale)

---

## Accessibility & Polish

- Keyboard navigation: Tab through inputs, Enter to send, Cmd/Ctrl+K for model switch
- ARIA labels: Comprehensive labels for screen readers
- Focus management: Trap focus in modals, restore on close
- Responsive: Sidebar collapses to drawer on mobile, single column comparison view
- Dark mode toggle: Persistent preference saved to localStorage
- Message timestamps: Relative time (e.g., "2 minutes ago") with absolute on hover