# AI Chat Hub - Unified Multi-Model Interface

## Overview
A unified chat interface that connects to multiple AI models (DeepSeek, ChatGPT, Claude, GLM, and Grok) through the agentrouter.org API. Users can seamlessly switch between different AI models, save conversations with full persistence, and access their chat history anytime.

## Features
- **Multi-Model Support**: Chat with 5 different AI models in one interface
  - DeepSeek (Purple accent)
  - ChatGPT/GPT-4o (Green accent)
  - Claude 3.5 Sonnet (Orange accent)
  - GLM-4 Plus (Blue accent)
  - Grok 2 (Red accent)
  
- **Conversation Persistence**: Full database-backed conversation and message storage
  - Auto-create conversations on first message
  - Save/load conversations across sessions
  - Conversation sidebar with management
  - Delete conversations with confirmation
  
- **Real-Time Streaming**: Get responses as they're generated with smooth streaming
- **Beautiful UI**: Clean, modern interface with dark mode support and collapsible sidebar
- **Markdown Support**: Rich text formatting with syntax-highlighted code blocks
- **Message Management**: Copy messages, view timestamps, and see model indicators

## Architecture

### Frontend (React + TypeScript)
- **Pages**: 
  - `/client/src/pages/chat.tsx` - Main chat interface with sidebar integration
  
- **Components**:
  - `conversation-sidebar.tsx` - Sidebar with conversation list and management
  - `model-selector.tsx` - Dropdown to switch between AI models
  - `message-bubble.tsx` - Display chat messages with markdown rendering and attachments
  - `chat-input.tsx` - Message input with auto-resize textarea and file upload
  - `ObjectUploader.tsx` - Uppy-based file upload dialog with drag-and-drop
  - `streaming-indicator.tsx` - Visual feedback during AI response generation
  - `empty-state.tsx` - Welcome screen for new conversations
  - `error-display.tsx` - Error handling UI
  - `theme-toggle.tsx` - Dark/light mode switcher
  - `theme-provider.tsx` - Theme state management

### Backend (Express + Node.js)
- **API Endpoints**:
  - `GET /api/conversations` - List all conversations
  - `GET /api/conversations/:id` - Get conversation with messages
  - `POST /api/conversations` - Create new conversation
  - `PATCH /api/conversations/:id` - Update conversation (title, model, tags)
  - `DELETE /api/conversations/:id` - Delete conversation (cascade deletes messages)
  - `POST /api/chat` - Chat completions with streaming and message persistence
  - `GET /api/prompts` - List all prompt templates
  - `POST /api/prompts` - Create new prompt template
  - `PATCH /api/prompts/:id` - Update prompt template
  - `DELETE /api/prompts/:id` - Delete prompt template
  - `GET /api/preferences` - Get user preferences
  - `PATCH /api/preferences` - Update user preferences
  - `POST /api/objects/upload` - Get presigned upload URL for file attachments
  - `POST /api/objects/normalize` - Normalize GCS URL to app-servable path
  - `GET /objects/:objectPath(*)` - Serve uploaded files from object storage
  
- **Integration**: 
  - AgentRouter API for unified access to multiple AI providers
  - Environment variable: `AGENTROUTER_API_KEY`
  - PostgreSQL database with Drizzle ORM
  - Replit App Storage (Google Cloud Storage) for file uploads

### Database Schema (PostgreSQL)
- **conversations**: id (serial PK), title, model, tags (text array), createdAt, updatedAt
- **messages**: id (serial PK), conversationId (FK), role, content, model, attachments (text array), timestamp
- **user_preferences**: id (serial PK), defaultModel, systemPrompts (JSON), modelParameters (JSON), theme, apiKey, updatedAt
- **prompt_templates**: id (serial PK), title, content, category, createdAt
- Relations: One conversation has many messages (cascade delete)

### Data Model
- **Conversation**: Database-backed conversation with metadata
- **Message**: User and assistant messages with persistence
- **AIModel**: Type-safe model selection (deepseek | chatgpt | claude | glm | grok)
- **ChatRequest**: Validated request schema with optional conversationId

## Technologies
- React with TypeScript
- Tailwind CSS + Shadcn UI components
- React Markdown + Syntax Highlighter
- Express.js backend with SSE streaming
- PostgreSQL database with Drizzle ORM
- TanStack Query for data fetching
- AgentRouter API integration

## Design System
- **Color Palette**: Custom HSL-based colors for each AI model
- **Typography**: Inter font family with JetBrains Mono for code
- **Spacing**: Consistent 4px-based spacing system
- **Dark Mode**: Full dark mode support with theme persistence

## User Preferences
- Default theme: Dark mode
- Streaming responses enabled by default
- Model-specific color coding for easy identification
- Conversations persist across sessions

## Recent Changes (October 16, 2025)

### Phase 1: Initial MVP
- All 5 AI models integrated via AgentRouter
- Real-time streaming responses with proper buffer handling
- Full markdown and code syntax highlighting
- Responsive design with mobile support
- Theme toggle functionality

### Phase 2: Conversation Persistence
- PostgreSQL database integration with Drizzle ORM
- Conversation CRUD operations (create, read, update, delete)
- Auto-create conversation on first message if none exists
- Message persistence for both user and assistant messages
- Conversation sidebar with collapsible toggle
- Conversation ordering by most recent activity (updatedAt)
- Delete confirmation dialog for conversations
- Full persistence across page reloads and sessions
- Query cache invalidation for real-time UI updates

### Phase 3: Conversation History Management
- Search across conversations by title or model name (real-time filtering)
- Inline rename with Enter/Escape keyboard shortcuts
- Proper component sizing using shadcn size props
- Edit/delete buttons visible on hover

### Phase 4: User Preferences & System Prompts
- Database: user_preferences table with defaultModel, systemPrompts (JSON), modelParameters (JSON), theme
- Storage layer: Auto-creates preferences, update with timestamp
- API routes: GET /api/preferences, PATCH /api/preferences with validation
- Settings dialog UI with three tabs:
  - General: Default model selector and theme selector
  - System Prompts: Per-model custom system prompts (injected into chat requests)
  - Parameters: Temperature, Top P, Max Tokens per model (applied to chat requests)
- Chat API integration: System prompts and model parameters from preferences applied to all chat requests
- Theme synchronization: Theme toggle and settings dialog both update preferences and theme provider
- Default model from preferences used for new conversations
- Full end-to-end integration: settings persist to database and affect actual chat behavior

### Phase 5: Prompt Library
- Database: prompt_templates table (id, title, content, category, createdAt)
- Full CRUD API routes: GET/POST/PATCH/DELETE /api/prompts
- Dialog UI with create/edit/delete functionality
- Categories: general, coding, writing, analysis, creative
- Quick-insert button in chat input to use saved prompts
- Prompt templates persist across sessions

### Phase 6: Conversation Tags
- Database: tags array column added to conversations table
- Tag CRUD via PATCH /api/conversations/:id
- Color-coded tag badges with deterministic hash-based colors
- Tag input UI with Enter to save, Escape to cancel
- Tag filtering in sidebar (filter by tag or view all)
- Click X on badge to remove tag
- Search includes tags in query filtering

### Phase 7: API Key Management
- Database: apiKey column (nullable text) added to user_preferences table
- Settings dialog: Password input field in General tab for AgentRouter API key
- Direct link to https://agentrouter.org/console/token to obtain API key
- Backend: Chat route prioritizes user's saved API key, falls back to environment variable
- Full CRUD: Add, update, and clear API key with database persistence
- Security: Password-masked input, secure storage, helpful error messages

### Phase 8: File Upload & Attachments (October 18, 2025)
- **Object Storage Integration**: Replit App Storage with Google Cloud Storage backend
- **Database Schema**: Added attachments array to messages table for multiple files per message
- **Upload Infrastructure**:
  - ObjectStorageService for file management with presigned URLs
  - ObjectAclPolicy for access control (public/private objects)
  - Upload dialog using Uppy with drag-and-drop, progress tracking
- **API Endpoints**:
  - POST /api/objects/upload - Get presigned upload URL
  - POST /api/objects/normalize - Server-side URL normalization (GCS → app path)
  - GET /objects/:objectPath(*) - Serve uploaded files
- **UI Components**:
  - ObjectUploader component with Uppy integration
  - Upload button in chat input (Paperclip icon)
  - Attachment preview in input area (removable before send)
  - Attachment display in message bubbles:
    - Images: Inline preview with lightbox click
    - Other files: Download button with file type icon
- **Chat Integration**: Attachments sent with messages to AI models, saved to database
- **Architecture**: Server-side URL normalization ensures proper environment variable access
- **Testing**: Full e2e test coverage for upload → display → download flow
