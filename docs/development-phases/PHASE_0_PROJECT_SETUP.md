# Phase 0: Project Setup and Foundation

## Overview
This phase establishes the foundational infrastructure for theCaliApp. We'll set up the development environment, initialize the project, and configure essential tools.

**Duration:** 2-3 days  
**Priority:** Critical  
**Dependencies:** None  

---

## 0.1 Development Environment Setup

### Tasks
- [ ] Install Node.js (v18+)
- [ ] Install React Native development tools
- [ ] Set up iOS development environment (Xcode)
- [ ] Set up Android development environment (Android Studio)
- [ ] Install VS Code with extensions

### Implementation Steps

```bash
# 1. Verify Node installation
node --version  # Should be 18.x or higher
npm --version   # Should be 9.x or higher

# 2. Install React Native CLI tools
npm install -g react-native-cli
npm install -g expo-cli
npm install -g eas-cli

# 3. Install additional tools
npm install -g typescript
npm install -g yarn
```

### VS Code Extensions
```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "msjsdiag.vscode-react-native",
    "dsznajder.es7-react-js-snippets",
    "quicktype.quicktype",
    "styled-components.vscode-styled-components",
    "mikestead.dotenv"
  ]
}
```

### Testing Checklist
- [ ] Node and npm versions correct
- [ ] React Native CLI installed and working
- [ ] iOS Simulator launches successfully
- [ ] Android Emulator launches successfully
- [ ] VS Code configured with extensions

---

## 0.2 Project Initialization

### Tasks
- [ ] Initialize React Native project with TypeScript
- [ ] Configure project structure
- [ ] Set up Git repository
- [ ] Configure .gitignore

### Implementation Steps

```bash
# 1. Create React Native project with TypeScript template
npx react-native init theCaliApp --template react-native-template-typescript

# Alternative with Expo (recommended for faster development)
npx create-expo-app theCaliApp --template blank-typescript
cd theCaliApp

# 2. Install Expo development build
npx expo install expo-dev-client

# 3. Initialize Git
git init
git add .
git commit -m "Initial commit: React Native TypeScript project"
```

### Project Structure Setup
```bash
# Create folder structure
mkdir -p src/{app,components,screens,services,hooks,utils,types,assets,config,store,navigation}
mkdir -p src/components/{common,workout,nutrition,progress}
mkdir -p src/services/{api,supabase,ai,offline}
mkdir -p src/types/models
mkdir -p src/assets/{images,fonts,animations}
mkdir -p __tests__/{unit,integration,e2e}
mkdir -p docs/development-phases
```

### .gitignore Configuration
```gitignore
# Dependencies
node_modules/
.pnp
.pnp.js

# Testing
coverage/

# Production
build/
dist/

# React Native
.expo/
*.jks
*.p8
*.p12
*.key
*.mobileprovision
*.orig.*
web-build/

# OS
.DS_Store
*.pem

# Environment
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# IDE
.idea/
.vscode/
*.swp
*.swo

# Debug
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# iOS
ios/Pods/
ios/*.xcworkspace
ios/*.xcodeproj/xcuserdata

# Android
android/.gradle/
android/app/build/
android/build/
*.apk
*.aab
```

### Testing Checklist
- [ ] Project runs on iOS: `npm run ios`
- [ ] Project runs on Android: `npm run android`
- [ ] TypeScript compilation works
- [ ] Folder structure created
- [ ] Git repository initialized

---

## 0.3 TypeScript Configuration

### Tasks
- [ ] Configure tsconfig.json
- [ ] Set up path aliases
- [ ] Configure strict type checking

### Implementation

**tsconfig.json:**
```json
{
  "extends": "@tsconfig/react-native/tsconfig.json",
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "jsx": "react-native",
    "strict": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "noImplicitAny": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "allowSyntheticDefaultImports": true,
    "baseUrl": "./",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"],
      "@screens/*": ["src/screens/*"],
      "@services/*": ["src/services/*"],
      "@hooks/*": ["src/hooks/*"],
      "@utils/*": ["src/utils/*"],
      "@types/*": ["src/types/*"],
      "@assets/*": ["src/assets/*"],
      "@config/*": ["src/config/*"],
      "@store/*": ["src/store/*"],
      "@navigation/*": ["src/navigation/*"]
    }
  },
  "exclude": [
    "node_modules",
    "babel.config.js",
    "metro.config.js",
    "jest.config.js",
    ".expo"
  ]
}
```

**babel.config.js:**
```javascript
module.exports = function(api) {
  api.cache(true);
  return {
    presets: ['babel-preset-expo'],
    plugins: [
      [
        'module-resolver',
        {
          root: ['./'],
          alias: {
            '@': './src',
            '@components': './src/components',
            '@screens': './src/screens',
            '@services': './src/services',
            '@hooks': './src/hooks',
            '@utils': './src/utils',
            '@types': './src/types',
            '@assets': './src/assets',
            '@config': './src/config',
            '@store': './src/store',
            '@navigation': './src/navigation'
          }
        }
      ]
    ]
  };
};
```

### Testing Checklist
- [ ] TypeScript compiles without errors
- [ ] Path aliases work correctly
- [ ] Strict mode enabled and working
- [ ] Auto-imports use path aliases

---

## 0.4 Code Quality Tools

### Tasks
- [ ] Set up ESLint
- [ ] Configure Prettier
- [ ] Set up Husky for pre-commit hooks
- [ ] Configure lint-staged

### Implementation

```bash
# Install ESLint and Prettier
npm install --save-dev eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin
npm install --save-dev prettier eslint-config-prettier eslint-plugin-prettier
npm install --save-dev eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-react-native

# Install Husky and lint-staged
npm install --save-dev husky lint-staged
npx husky-init && npm install
```

**.eslintrc.js:**
```javascript
module.exports = {
  root: true,
  parser: '@typescript-eslint/parser',
  parserOptions: {
    ecmaVersion: 2022,
    sourceType: 'module',
    ecmaFeatures: {
      jsx: true,
    },
    project: './tsconfig.json',
  },
  plugins: [
    '@typescript-eslint',
    'react',
    'react-hooks',
    'react-native',
    'prettier',
  ],
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended',
    'plugin:react/recommended',
    'plugin:react-hooks/recommended',
    'plugin:react-native/all',
    'prettier',
  ],
  rules: {
    'prettier/prettier': 'error',
    'react/react-in-jsx-scope': 'off',
    'react/prop-types': 'off',
    '@typescript-eslint/explicit-module-boundary-types': 'off',
    '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    'react-native/no-inline-styles': 'warn',
    'react-native/no-raw-text': ['error', { skip: ['Button'] }],
  },
  settings: {
    react: {
      version: 'detect',
    },
  },
};
```

**.prettierrc:**
```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "bracketSpacing": true,
  "jsxBracketSameLine": false,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

**package.json scripts:**
```json
{
  "scripts": {
    "lint": "eslint . --ext .js,.jsx,.ts,.tsx",
    "lint:fix": "eslint . --ext .js,.jsx,.ts,.tsx --fix",
    "format": "prettier --write \"src/**/*.{js,jsx,ts,tsx,json,css,md}\"",
    "type-check": "tsc --noEmit",
    "pre-commit": "lint-staged"
  },
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,css,md}": [
      "prettier --write"
    ]
  }
}
```

### Testing Checklist
- [ ] ESLint runs without errors
- [ ] Prettier formats code correctly
- [ ] Pre-commit hooks work
- [ ] Type checking passes

---

## 0.5 Testing Framework Setup

### Tasks
- [ ] Configure Jest
- [ ] Set up React Native Testing Library
- [ ] Configure test coverage
- [ ] Create test utilities

### Implementation

```bash
# Install testing dependencies
npm install --save-dev jest @testing-library/react-native @testing-library/jest-native
npm install --save-dev @types/jest jest-expo
npm install --save-dev react-test-renderer
```

**jest.config.js:**
```javascript
module.exports = {
  preset: 'jest-expo',
  testEnvironment: 'node',
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
  transformIgnorePatterns: [
    'node_modules/(?!((jest-)?react-native|@react-native(-community)?)|expo(nent)?|@expo(nent)?/.*|@expo-google-fonts/.*|react-navigation|@react-navigation/.*|@unimodules/.*|unimodules|sentry-expo|native-base|react-native-svg)',
  ],
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
    '^@components/(.*)$': '<rootDir>/src/components/$1',
    '^@screens/(.*)$': '<rootDir>/src/screens/$1',
    '^@services/(.*)$': '<rootDir>/src/services/$1',
    '^@hooks/(.*)$': '<rootDir>/src/hooks/$1',
    '^@utils/(.*)$': '<rootDir>/src/utils/$1',
    '^@types/(.*)$': '<rootDir>/src/types/$1',
  },
  collectCoverageFrom: [
    'src/**/*.{ts,tsx}',
    '!src/**/*.d.ts',
    '!src/**/*.test.{ts,tsx}',
    '!src/**/index.ts',
  ],
  coverageThresholds: {
    global: {
      branches: 70,
      functions: 70,
      lines: 70,
      statements: 70,
    },
  },
};
```

**jest.setup.js:**
```javascript
import '@testing-library/jest-native/extend-expect';

// Mock native modules
jest.mock('react-native/Libraries/Animated/NativeAnimatedHelper');
jest.mock('@react-native-async-storage/async-storage', () =>
  require('@react-native-async-storage/async-storage/jest/async-storage-mock')
);

// Global test utilities
global.testUtils = {
  timeout: (ms) => new Promise((resolve) => setTimeout(resolve, ms)),
};
```

**Sample test file (src/utils/__tests__/sample.test.ts):**
```typescript
describe('Sample Test Suite', () => {
  it('should pass basic test', () => {
    expect(1 + 1).toBe(2);
  });

  it('should handle async operations', async () => {
    const result = await Promise.resolve('success');
    expect(result).toBe('success');
  });
});
```

### Testing Checklist
- [ ] Jest runs successfully: `npm test`
- [ ] Sample tests pass
- [ ] Coverage reports generate
- [ ] Test utilities work

---

## 0.6 Environment Configuration

### Tasks
- [ ] Set up environment variables
- [ ] Configure development, staging, and production environments
- [ ] Set up secrets management

### Implementation

```bash
# Install dotenv
npm install react-native-dotenv
```

**.env.example:**
```env
# API Configuration
API_BASE_URL=http://localhost:8000/api/v1
API_TIMEOUT=30000

# Supabase Configuration
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key

# AI Configuration
GROQ_API_KEY=your_groq_api_key
GROQ_API_URL=https://api.groq.com/v1

# App Configuration
APP_NAME=theCaliApp
APP_VERSION=1.0.0
ENVIRONMENT=development

# Feature Flags
ENABLE_AI_FEATURES=true
ENABLE_OFFLINE_MODE=true
ENABLE_ANALYTICS=false
```

**src/config/env.ts:**
```typescript
import Config from 'react-native-config';

interface Environment {
  API_BASE_URL: string;
  API_TIMEOUT: number;
  SUPABASE_URL: string;
  SUPABASE_ANON_KEY: string;
  GROQ_API_KEY: string;
  GROQ_API_URL: string;
  APP_NAME: string;
  APP_VERSION: string;
  ENVIRONMENT: 'development' | 'staging' | 'production';
  ENABLE_AI_FEATURES: boolean;
  ENABLE_OFFLINE_MODE: boolean;
  ENABLE_ANALYTICS: boolean;
}

export const env: Environment = {
  API_BASE_URL: Config.API_BASE_URL || 'http://localhost:8000/api/v1',
  API_TIMEOUT: parseInt(Config.API_TIMEOUT || '30000', 10),
  SUPABASE_URL: Config.SUPABASE_URL || '',
  SUPABASE_ANON_KEY: Config.SUPABASE_ANON_KEY || '',
  GROQ_API_KEY: Config.GROQ_API_KEY || '',
  GROQ_API_URL: Config.GROQ_API_URL || 'https://api.groq.com/v1',
  APP_NAME: Config.APP_NAME || 'theCaliApp',
  APP_VERSION: Config.APP_VERSION || '1.0.0',
  ENVIRONMENT: (Config.ENVIRONMENT as Environment['ENVIRONMENT']) || 'development',
  ENABLE_AI_FEATURES: Config.ENABLE_AI_FEATURES === 'true',
  ENABLE_OFFLINE_MODE: Config.ENABLE_OFFLINE_MODE === 'true',
  ENABLE_ANALYTICS: Config.ENABLE_ANALYTICS === 'true',
};

// Validate required environment variables
const requiredVars = ['SUPABASE_URL', 'SUPABASE_ANON_KEY'];
requiredVars.forEach((varName) => {
  if (!Config[varName]) {
    throw new Error(`Missing required environment variable: ${varName}`);
  }
});
```

### Testing Checklist
- [ ] Environment variables load correctly
- [ ] Different .env files for different environments
- [ ] Secrets not committed to Git
- [ ] Config validation works

---

## 0.7 Basic App Shell

### Tasks
- [ ] Create basic App component
- [ ] Set up error boundary
- [ ] Create loading screen
- [ ] Verify platform-specific code works

### Implementation

**src/app/App.tsx:**
```typescript
import React, { useEffect } from 'react';
import { StatusBar, LogBox } from 'react-native';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import { ErrorBoundary } from '@components/common/ErrorBoundary';
import { LoadingScreen } from '@screens/LoadingScreen';

// Ignore specific warnings in development
if (__DEV__) {
  LogBox.ignoreLogs([
    'Non-serializable values were found in the navigation state',
  ]);
}

export default function App() {
  const [isReady, setIsReady] = React.useState(false);

  useEffect(() => {
    // Initialize app
    const initializeApp = async () => {
      try {
        // Load fonts, assets, etc.
        await new Promise(resolve => setTimeout(resolve, 1000)); // Simulate loading
        setIsReady(true);
      } catch (error) {
        console.error('App initialization failed:', error);
      }
    };

    initializeApp();
  }, []);

  if (!isReady) {
    return <LoadingScreen />;
  }

  return (
    <ErrorBoundary>
      <SafeAreaProvider>
        <StatusBar barStyle="dark-content" backgroundColor="#FFFFFF" />
        {/* App content will go here */}
      </SafeAreaProvider>
    </ErrorBoundary>
  );
}
```

**src/components/common/ErrorBoundary/ErrorBoundary.tsx:**
```typescript
import React, { Component, ErrorInfo, ReactNode } from 'react';
import { View, Text, StyleSheet, Button } from 'react-native';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error('ErrorBoundary caught:', error, errorInfo);
    // TODO: Log to error reporting service
  }

  handleReset = () => {
    this.setState({ hasError: false, error: null });
  };

  render() {
    if (this.state.hasError) {
      if (this.props.fallback) {
        return this.props.fallback;
      }

      return (
        <View style={styles.container}>
          <Text style={styles.title}>Oops! Something went wrong</Text>
          <Text style={styles.message}>
            {this.state.error?.message || 'An unexpected error occurred'}
          </Text>
          <Button title="Try Again" onPress={this.handleReset} />
        </View>
      );
    }

    return this.props.children;
  }
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
  },
  title: {
    fontSize: 20,
    fontWeight: 'bold',
    marginBottom: 10,
  },
  message: {
    fontSize: 16,
    textAlign: 'center',
    marginBottom: 20,
    color: '#666',
  },
});
```

**src/screens/LoadingScreen/LoadingScreen.tsx:**
```typescript
import React from 'react';
import { View, ActivityIndicator, StyleSheet, Text } from 'react-native';

export const LoadingScreen: React.FC = () => {
  return (
    <View style={styles.container}>
      <ActivityIndicator size="large" color="#4F46E5" />
      <Text style={styles.text}>Loading theCaliApp...</Text>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#FFFFFF',
  },
  text: {
    marginTop: 20,
    fontSize: 16,
    color: '#6B7280',
  },
});
```

### Testing Checklist
- [ ] App launches without errors
- [ ] Error boundary catches errors
- [ ] Loading screen displays
- [ ] Platform-specific code works (iOS/Android)

---

## 0.8 Documentation

### Tasks
- [ ] Create README.md
- [ ] Document setup instructions
- [ ] Create CONTRIBUTING.md
- [ ] Set up API documentation structure

### Implementation

**README.md:**
```markdown
# theCaliApp

AI-powered fitness tracking app for home workouts and calisthenics.

## 🚀 Quick Start

### Prerequisites
- Node.js v18+
- React Native development environment
- iOS: Xcode 14+
- Android: Android Studio

### Installation
1. Clone the repository
2. Install dependencies: `npm install`
3. iOS setup: `cd ios && pod install`
4. Copy `.env.example` to `.env` and fill in values

### Running the App
- iOS: `npm run ios`
- Android: `npm run android`
- Tests: `npm test`

## 📁 Project Structure
```
src/
├── app/         # App initialization
├── components/  # Reusable components  
├── screens/     # Screen components
├── services/    # External services
├── navigation/  # Navigation config
└── utils/       # Utilities
```

## 🧪 Testing
Run tests: `npm test`
Coverage: `npm run test:coverage`

## 📄 License
MIT
```

### Testing Checklist
- [ ] Documentation is clear and accurate
- [ ] Setup instructions work for new developers
- [ ] All commands in docs work correctly

---

## Verification & Sign-off

### Final Checklist
- [ ] Development environment fully configured
- [ ] Project structure established
- [ ] TypeScript configured with strict mode
- [ ] Linting and formatting tools working
- [ ] Testing framework operational
- [ ] Environment variables configured
- [ ] Basic app shell running
- [ ] Documentation complete

### Success Metrics
- App runs on both iOS and Android
- Zero TypeScript errors
- All tests pass
- Pre-commit hooks functioning
- Clean Git repository

### Next Phase
Once all items are checked, proceed to Phase 1: Core Infrastructure

---

## Notes
- Keep all credentials in `.env` file (never commit)
- Run tests after each major change
- Commit frequently with clear messages
- Document any deviations from the plan

**Phase Completed Date:** ___________  
**Signed Off By:** ___________
