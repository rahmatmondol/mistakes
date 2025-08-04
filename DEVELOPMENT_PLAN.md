# Mistakes App - Step-by-Step Development Plan

## Project Overview
A comprehensive development plan for building the Mistakes voice messaging app in React Native, broken down into manageable steps for each screen and feature.

## Design Reference
**Figma Design Link:** https://www.figma.com/design/VNl1yUs5ZZOzRzo1e4upxD/Mistake-App%E2%9C%85?node-id=0-1&p=f&t=PYyGghu8d1XBNAuj-0

### Design Implementation Requirements
- **Pixel-Perfect Implementation**: All screens must match the Figma design exactly
- **Color Accuracy**: Use exact hex colors from Figma design system
- **Typography**: Match font families, sizes, weights, and line heights precisely
- **Spacing**: Implement exact margins, paddings, and component spacing
- **Component States**: Include all design states (default, hover, active, disabled, error)
- **Responsive Design**: Ensure designs work across different screen sizes
- **Design System**: Extract and reuse design tokens (colors, typography, spacing) from Figma

---

## Phase 1: Project Setup & Foundation

### Step 1.1: Initialize React Native Project
```bash
npx react-native init MistakesApp
cd MistakesApp
```

### Step 1.2: Install Core Dependencies
```bash
npm install @react-navigation/native @react-navigation/stack @react-navigation/bottom-tabs
npm install react-native-screens react-native-safe-area-context
npm install @react-native-async-storage/async-storage
npm install react-native-vector-icons
npm install react-native-svg
npm install react-native-linear-gradient
```

### Step 1.3: Project Structure Setup
```
src/
├── components/
│   ├── common/
│   ├── forms/
│   └── ui/
├── screens/
│   ├── auth/
│   ├── onboarding/
│   └── main/
├── navigation/
├── services/
├── utils/
├── constants/
└── assets/
```

---

## Phase 2: Static UI Templates (Screen by Screen)

### Step 2.1: Welcome Screen Template
**Figma Reference:** Welcome screen in Sign in Flow section

**Files to create:**
- `src/screens/onboarding/WelcomeScreen.js`
- `src/components/ui/PrimaryButton.js`
- `src/components/ui/StatusBar.js`

**Design Specifications from Figma:**
- **Background**: Gradient background with two ellipses (purple/blue gradient)
- **Status Bar**: Custom status bar showing "9:41" with signal, wifi, and battery icons
- **Illustration**: Custom SVG illustration with people/voice communication theme
- **Title**: "Welcome to Mistakes?" with "Your Voice, Your Connection." subtitle
- **Description**: "Make authentic connections—one voice at a time. Discover new people by listening to their 10‑second intros. Stay anonymous until you're ready."
- **Button**: "Get Started" button with gradient background and arrow icon
- **Typography**: Specific font weights and sizes as per Figma
- **Colors**: Extract exact hex values from Figma design

**Tasks:**
- [ ] Create welcome screen layout matching Figma exactly
- [ ] Add custom illustration (export from Figma as SVG)
- [ ] Implement "Get Started" button with exact styling
- [ ] Add status bar component with precise positioning
- [ ] Apply gradient backgrounds matching Figma
- [ ] Ensure text styling matches Figma typography

### Step 2.2: Login Screen Template
**Figma Reference:** Login pages with active/inactive states and error handling

**Files to create:**
- `src/screens/auth/LoginScreen.js`
- `src/components/forms/InputField.js`
- `src/components/ui/SocialButton.js`

**Design Specifications from Figma:**
- **Input Fields**: Email and Password fields with specific styling
  - Placeholder state: Light gray text with icons (SMS, Lock)
  - Filled state: Dark text with maintained icon styling
  - Error state: Red border and error message styling
- **Social Buttons**: Google and Apple login buttons with exact brand styling
- **Primary Button**: Login button matching the design system
- **Typography**: Consistent with welcome screen typography
- **Layout**: Precise spacing and alignment as shown in Figma
- **Icons**: SMS icon for email, Lock icon for password

**Tasks:**
- [ ] Create login form layout matching Figma design
- [ ] Implement input field component with all states (placeholder, filled, error)
- [ ] Add email input with SMS icon
- [ ] Add password input with lock icon and show/hide functionality
- [ ] Create Google and Apple social login buttons with exact styling
- [ ] Add "Forgot Password" link with proper styling
- [ ] Implement form validation states matching Figma error designs

### Step 2.3: Register Screen Template
**Figma Reference:** Registration pages with validation states

**Files to create:**
- `src/screens/auth/RegisterScreen.js`
- `src/components/forms/CheckboxField.js`

**Design Specifications from Figma:**
- **Form Fields**: Consistent with login screen styling
- **Checkbox Component**: Custom checkbox design for terms acceptance
- **Button Styling**: Registration button matching primary button design
- **Validation States**: Error states for all form fields
- **Layout**: Proper spacing and field arrangement
- **Icons**: Consistent iconography with login screen

**Tasks:**
- [ ] Create registration form layout matching Figma
- [ ] Add name, email, password fields with consistent styling
- [ ] Add confirm password field
- [ ] Create custom checkbox component for terms & conditions
- [ ] Add registration button with exact Figma styling
- [ ] Implement form validation UI matching error states

### Step 2.4: Forgot Password Screen Template
**Figma Reference:** Complete password recovery flow with OTP verification

**Files to create:**
- `src/screens/auth/ForgotPasswordScreen.js`
- `src/screens/auth/OTPVerificationScreen.js`
- `src/screens/auth/ResetPasswordScreen.js`

**Design Specifications from Figma:**
- **Forgot Password**: Email input with send button
- **OTP Screen**: 6-digit input fields with specific styling
- **Reset Password**: New password and confirm password fields
- **Success States**: Confirmation screens with appropriate messaging
- **Navigation**: Back button and progress indicators

**Tasks:**
- [ ] Create forgot password form matching Figma layout
- [ ] Add email input with consistent styling
- [ ] Create OTP verification screen with 6-digit input design
- [ ] Implement OTP input fields with proper spacing
- [ ] Create reset password form with validation
- [ ] Add success confirmation screens matching Figma

### Step 2.5: Profile Setup Screens Template
**Files to create:**
- `src/screens/onboarding/ProfileSetupScreen.js`
- `src/screens/onboarding/AvatarSelectionScreen.js`
- `src/screens/onboarding/VoiceBioScreen.js`
- `src/screens/onboarding/InterestsScreen.js`

**Tasks:**
- [ ] Create profile setup flow
- [ ] Add avatar selection grid
- [ ] Create voice bio recording interface
- [ ] Add interests selection screen
- [ ] Implement progress indicator

### Step 2.6: Main App Screens Template
**Files to create:**
- `src/screens/main/HomeScreen.js`
- `src/screens/main/DiscoverScreen.js`
- `src/screens/main/ConversationsScreen.js`
- `src/screens/main/ProfileScreen.js`
- `src/screens/main/SettingsScreen.js`

**Tasks:**
- [ ] Create bottom tab navigation
- [ ] Add home screen with voice messages
- [ ] Create discover screen layout
- [ ] Add conversations list screen
- [ ] Create user profile screen
- [ ] Add settings screen

### Step 2.7: Voice Features Screens Template
**Files to create:**
- `src/screens/voice/VoiceCallScreen.js`
- `src/screens/voice/VoiceRecordingScreen.js`
- `src/components/voice/VoicePlayer.js`
- `src/components/voice/VoiceRecorder.js`

**Tasks:**
- [ ] Create voice call interface
- [ ] Add voice recording screen
- [ ] Create voice message player
- [ ] Add waveform visualization
- [ ] Implement call controls UI

---

## Phase 3: Component Library & Design System

### Step 3.1: UI Components
**Design System from Figma:**

**Files to create:**
- `src/components/ui/Button.js` (Primary, Secondary, Text)
- `src/components/ui/Input.js` (Text, Password, Email)
- `src/components/ui/Card.js`
- `src/components/ui/Modal.js`
- `src/components/ui/Loading.js`
- `src/constants/designTokens.js` (Colors, Typography, Spacing)

**Figma Component Specifications:**
- **Button Component**: Extract exact styling from Figma button variants
  - Primary: Gradient background, white text, specific border radius
  - Secondary: Outlined version with transparent background
  - States: Default, hover, active, disabled
- **Input Component**: Match Figma input field designs exactly
  - Field variants: Email, Password with different icons
  - States: Placeholder, Filled, Error with specific colors
- **Design Tokens**: Extract from Figma
  - Colors: Primary, secondary, error, text colors
  - Typography: Font families, sizes, weights, line heights
  - Spacing: Margins, paddings, component spacing
  - Border radius: Button and input field radius values

### Step 3.2: Form Components
**Files to create:**
- `src/components/forms/FormField.js`
- `src/components/forms/FormValidation.js`
- `src/components/forms/FormButton.js`

### Step 3.3: Navigation Components
**Files to create:**
- `src/navigation/AuthNavigator.js`
- `src/navigation/MainNavigator.js`
- `src/navigation/OnboardingNavigator.js`
- `src/navigation/RootNavigator.js`

---

## Phase 4: Functionality Implementation (Screen by Screen)

### Step 4.1: Welcome Screen Functionality
- [ ] Add navigation to login/register
- [ ] Implement app state management
- [ ] Add splash screen logic

### Step 4.2: Authentication Functionality
- [ ] Implement login logic
- [ ] Add registration functionality
- [ ] Create password reset flow
- [ ] Add social authentication
- [ ] Implement form validation
- [ ] Add error handling

### Step 4.3: Profile Setup Functionality
- [ ] Add image picker for avatars
- [ ] Implement voice recording
- [ ] Add interests selection logic
- [ ] Create profile completion tracking

### Step 4.4: Voice Features Functionality
- [ ] Implement voice recording
- [ ] Add voice playback
- [ ] Create voice call functionality
- [ ] Add real-time communication

### Step 4.5: Main App Functionality
- [ ] Implement user discovery
- [ ] Add messaging functionality
- [ ] Create conversation management
- [ ] Add notification system

---

## Phase 5: Backend Development

### Step 5.1: Database Schema Design
**Tables to create:**

#### Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  username VARCHAR(50) UNIQUE,
  full_name VARCHAR(100),
  avatar_url TEXT,
  voice_bio_url TEXT,
  bio TEXT,
  date_of_birth DATE,
  gender VARCHAR(20),
  location JSONB,
  interests TEXT[],
  is_verified BOOLEAN DEFAULT FALSE,
  is_active BOOLEAN DEFAULT TRUE,
  privacy_settings JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Voice Messages Table
```sql
CREATE TABLE voice_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  sender_id UUID REFERENCES users(id),
  receiver_id UUID REFERENCES users(id),
  conversation_id UUID REFERENCES conversations(id),
  audio_url TEXT NOT NULL,
  duration INTEGER NOT NULL,
  transcript TEXT,
  is_read BOOLEAN DEFAULT FALSE,
  message_type VARCHAR(20) DEFAULT 'voice',
  created_at TIMESTAMP DEFAULT NOW()
);
```

#### Conversations Table
```sql
CREATE TABLE conversations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  participant_one_id UUID REFERENCES users(id),
  participant_two_id UUID REFERENCES users(id),
  last_message_id UUID,
  last_activity TIMESTAMP DEFAULT NOW(),
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT NOW()
);
```

#### Voice Calls Table
```sql
CREATE TABLE voice_calls (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  caller_id UUID REFERENCES users(id),
  receiver_id UUID REFERENCES users(id),
  call_status VARCHAR(20) DEFAULT 'initiated',
  start_time TIMESTAMP,
  end_time TIMESTAMP,
  duration INTEGER,
  call_quality_rating INTEGER,
  created_at TIMESTAMP DEFAULT NOW()
);
```

#### User Connections Table
```sql
CREATE TABLE user_connections (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  requester_id UUID REFERENCES users(id),
  addressee_id UUID REFERENCES users(id),
  status VARCHAR(20) DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Discovery Queue Table
```sql
CREATE TABLE discovery_queue (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  voice_intro_url TEXT NOT NULL,
  is_active BOOLEAN DEFAULT TRUE,
  view_count INTEGER DEFAULT 0,
  like_count INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### Step 5.2: API Endpoints Design

#### Authentication Endpoints
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `POST /api/auth/refresh-token`
- `POST /api/auth/forgot-password`
- `POST /api/auth/reset-password`
- `POST /api/auth/verify-otp`

#### User Management Endpoints
- `GET /api/users/profile`
- `PUT /api/users/profile`
- `POST /api/users/upload-avatar`
- `POST /api/users/upload-voice-bio`
- `GET /api/users/discover`
- `POST /api/users/connect`

#### Voice Message Endpoints
- `POST /api/messages/send-voice`
- `GET /api/messages/conversation/:id`
- `PUT /api/messages/:id/read`
- `DELETE /api/messages/:id`

#### Voice Call Endpoints
- `POST /api/calls/initiate`
- `PUT /api/calls/:id/accept`
- `PUT /api/calls/:id/reject`
- `PUT /api/calls/:id/end`
- `GET /api/calls/history`

### Step 5.3: Backend Implementation
**Technology Stack:**
- Node.js with Express.js
- PostgreSQL database
- Socket.io for real-time communication
- AWS S3 for file storage
- JWT for authentication
- WebRTC for voice calls

**Files to create:**
- `server/app.js`
- `server/routes/auth.js`
- `server/routes/users.js`
- `server/routes/messages.js`
- `server/routes/calls.js`
- `server/middleware/auth.js`
- `server/models/User.js`
- `server/models/Message.js`
- `server/services/socketService.js`
- `server/services/fileUpload.js`

---

## Phase 6: Admin Panel Development

### Step 6.1: Admin Panel Design
**Technology Stack:**
- React.js with Material-UI
- Admin dashboard for user management
- Content moderation tools
- Analytics and reporting

### Step 6.2: Admin Features

#### User Management
- [ ] User list with search and filters
- [ ] User profile viewing
- [ ] Account suspension/activation
- [ ] User verification management

#### Content Moderation
- [ ] Voice message review queue
- [ ] Reported content management
- [ ] Automated content filtering
- [ ] Community guidelines enforcement

#### Analytics Dashboard
- [ ] User registration metrics
- [ ] App usage statistics
- [ ] Voice message analytics
- [ ] Call quality metrics
- [ ] User engagement reports

#### System Management
- [ ] App configuration settings
- [ ] Push notification management
- [ ] Feature flag controls
- [ ] System health monitoring

### Step 6.3: Admin Panel Implementation
**Files to create:**
- `admin/src/components/Dashboard.js`
- `admin/src/components/UserManagement.js`
- `admin/src/components/ContentModeration.js`
- `admin/src/components/Analytics.js`
- `admin/src/services/adminAPI.js`

---

## Phase 7: Integration & Testing

### Step 7.1: Frontend-Backend Integration
- [ ] Connect React Native app to backend APIs
- [ ] Implement real-time messaging
- [ ] Add voice call functionality
- [ ] Test file upload/download

### Step 7.2: Testing
- [ ] Unit testing for components
- [ ] Integration testing for APIs
- [ ] End-to-end testing
- [ ] Voice quality testing
- [ ] Performance testing

### Step 7.3: Deployment
- [ ] Backend deployment (AWS/Heroku)
- [ ] Database setup (PostgreSQL)
- [ ] File storage setup (AWS S3)
- [ ] Mobile app build and testing
- [ ] Admin panel deployment

---

## Development Timeline

### Week 1-2: Project Setup & Foundation
- Environment setup
- Project structure
- Core dependencies

### Week 3-6: Static UI Templates
- Welcome screen
- Authentication screens
- Profile setup screens
- Main app screens

### Week 7-8: Component Library
- UI components
- Form components
- Navigation setup

### Week 9-12: Functionality Implementation
- Authentication logic
- Voice features
- User interactions

### Week 13-16: Backend Development
- Database setup
- API development
- Real-time features

### Week 17-18: Admin Panel
- Admin dashboard
- Content moderation
- Analytics

### Week 19-20: Integration & Testing
- Frontend-backend integration
- Testing and bug fixes
- Deployment preparation

---

## Next Steps

1. **Start with Step 1.1**: Initialize the React Native project
2. **Follow each step sequentially**: Complete one screen at a time
3. **Test each component**: Ensure UI matches Figma designs
4. **Regular commits**: Save progress after each completed step
5. **Documentation**: Update this plan as development progresses

---

*This plan provides a clear roadmap for building the Mistakes app step by step. Each phase builds upon the previous one, ensuring a solid foundation and manageable development process.*