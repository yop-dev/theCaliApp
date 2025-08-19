# Mobile Development Best Practices Guide
## React Native + TypeScript (2025)

### theCaliApp Technical Standards & Guidelines

**Version:** 1.0.0  
**Last Updated:** December 2024  
**Platform:** React Native + TypeScript  
**Target:** iOS & Android  

---

## Table of Contents

1. [Architecture & Project Structure](#1-architecture--project-structure)
2. [State Management](#2-state-management)
3. [Navigation](#3-navigation)
4. [UI & Styling](#4-ui--styling)
5. [API Integration](#5-api-integration)
6. [Performance Optimization](#6-performance-optimization)
7. [Testing & Quality Assurance](#7-testing--quality-assurance)
8. [Security Best Practices](#8-security-best-practices)
9. [Documentation & Maintainability](#9-documentation--maintainability)
10. [Code Standards & Patterns](#10-code-standards--patterns)

---

## 1. Architecture & Project Structure

### 1.1 Folder Structure

```
src/
├── app/                      # App entry points and providers
│   ├── App.tsx              # Main app component
│   ├── Providers.tsx        # All context providers
│   └── AppNavigator.tsx     # Root navigation
│
├── components/              # Reusable components
│   ├── common/             # Generic components
│   │   ├── Button/
│   │   │   ├── Button.tsx
│   │   │   ├── Button.styles.ts
│   │   │   ├── Button.types.ts
│   │   │   ├── Button.test.tsx
│   │   │   └── index.ts
│   │   ├── Input/
│   │   ├── Card/
│   │   └── Modal/
│   │
│   ├── workout/            # Domain-specific components
│   │   ├── ExerciseCard/
│   │   ├── WorkoutTimer/
│   │   └── SetCounter/
│   │
│   └── nutrition/          # Nutrition components
│       ├── FoodItem/
│       ├── MacroChart/
│       └── CalorieCounter/
│
├── screens/                # Screen components
│   ├── auth/
│   │   ├── LoginScreen/
│   │   │   ├── LoginScreen.tsx
│   │   │   ├── LoginScreen.styles.ts
│   │   │   ├── LoginScreen.hooks.ts
│   │   │   └── LoginScreen.test.tsx
│   │   └── SignupScreen/
│   │
│   ├── workout/
│   │   ├── WorkoutListScreen/
│   │   ├── WorkoutDetailScreen/
│   │   └── ExerciseScreen/
│   │
│   └── profile/
│       └── ProfileScreen/
│
├── navigation/             # Navigation configuration
│   ├── types.ts           # Navigation type definitions
│   ├── RootNavigator.tsx
│   ├── AuthNavigator.tsx
│   ├── TabNavigator.tsx
│   └── linking.ts         # Deep linking config
│
├── services/              # External services & API
│   ├── api/
│   │   ├── client.ts     # API client setup
│   │   ├── endpoints/    # API endpoint definitions
│   │   │   ├── auth.ts
│   │   │   ├── workouts.ts
│   │   │   └── nutrition.ts
│   │   └── types/        # API type definitions
│   │
│   ├── supabase/         # Supabase integration
│   │   ├── client.ts
│   │   ├── auth.ts
│   │   └── storage.ts
│   │
│   └── ai/               # AI service integration
│       ├── groq.ts
│       └── prompts.ts
│
├── store/                # State management
│   ├── slices/          # Redux slices (if using RTK)
│   │   ├── authSlice.ts
│   │   ├── workoutSlice.ts
│   │   └── nutritionSlice.ts
│   │
│   ├── queries/         # React Query hooks
│   │   ├── useWorkouts.ts
│   │   ├── useMeals.ts
│   │   └── useProfile.ts
│   │
│   └── contexts/        # React contexts
│       ├── ThemeContext.tsx
│       └── NotificationContext.tsx
│
├── hooks/               # Custom hooks
│   ├── useAuth.ts
│   ├── useWorkoutTimer.ts
│   ├── useOfflineSync.ts
│   ├── useDebounce.ts
│   └── useKeyboard.ts
│
├── utils/               # Utility functions
│   ├── dates.ts
│   ├── formatters.ts
│   ├── validators.ts
│   ├── calculations.ts
│   └── constants.ts
│
├── types/               # TypeScript type definitions
│   ├── models/         # Data models
│   │   ├── User.ts
│   │   ├── Workout.ts
│   │   ├── Exercise.ts
│   │   └── Meal.ts
│   │
│   ├── api.types.ts   # API response types
│   ├── navigation.types.ts
│   └── global.d.ts    # Global type declarations
│
├── assets/             # Static assets
│   ├── images/
│   ├── fonts/
│   └── animations/
│
├── config/             # App configuration
│   ├── env.ts         # Environment variables
│   ├── api.config.ts
│   └── app.config.ts
│
└── __tests__/          # Test utilities and mocks
    ├── setup.ts
    ├── mocks/
    └── utils/
```

### 1.2 TypeScript Configuration

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "jsx": "react-native",
    "strict": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "noImplicitAny": true,
    "alwaysStrict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "allowSyntheticDefaultImports": true,
    "baseUrl": "./src",
    "paths": {
      "@components/*": ["components/*"],
      "@screens/*": ["screens/*"],
      "@services/*": ["services/*"],
      "@hooks/*": ["hooks/*"],
      "@utils/*": ["utils/*"],
      "@types/*": ["types/*"],
      "@assets/*": ["assets/*"],
      "@config/*": ["config/*"],
      "@store/*": ["store/*"],
      "@navigation/*": ["navigation/*"]
    }
  },
  "exclude": ["node_modules", "babel.config.js", "metro.config.js", "jest.config.js"]
}
```

### 1.3 Architecture Principles

```typescript
/**
 * ARCHITECTURE PRINCIPLES:
 * 
 * 1. Separation of Concerns
 *    - UI components don't contain business logic
 *    - Services handle external communications
 *    - Hooks encapsulate reusable logic
 * 
 * 2. Single Responsibility
 *    - Each module has one clear purpose
 *    - Components do one thing well
 * 
 * 3. Dependency Injection
 *    - Use contexts and props for dependencies
 *    - Avoid hard-coded dependencies
 * 
 * 4. Composition over Inheritance
 *    - Use component composition
 *    - Leverage custom hooks for shared logic
 */
```

---

## 2. State Management

### 2.1 State Management Strategy

```typescript
/**
 * State Management Architecture (2025 Best Practices)
 * 
 * 1. React Query (TanStack Query) - Server state
 * 2. Zustand - Client state (lightweight alternative to Redux)
 * 3. React Context - Theme, auth, and app-wide settings
 * 4. Local component state - UI state
 */
```

### 2.2 React Query Setup

```typescript
// services/api/queryClient.ts
import { QueryClient } from '@tanstack/react-query';
import NetInfo from '@react-native-community/netinfo';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: (failureCount, error: any) => {
        // Don't retry on 4xx errors
        if (error?.status >= 400 && error?.status < 500) {
          return false;
        }
        return failureCount < 3;
      },
      retryDelay: attemptIndex => Math.min(1000 * 2 ** attemptIndex, 30000),
      staleTime: 5 * 60 * 1000, // 5 minutes
      cacheTime: 10 * 60 * 1000, // 10 minutes
      refetchOnWindowFocus: false,
      refetchOnReconnect: 'always',
    },
    mutations: {
      retry: 1,
      onError: (error) => {
        // Global error handling
        console.error('Mutation error:', error);
      },
    },
  },
});

// Network state management
NetInfo.addEventListener(state => {
  if (state.isConnected) {
    queryClient.resumePausedMutations();
  }
});
```

### 2.3 Custom Query Hook Example

```typescript
// store/queries/useWorkouts.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { workoutApi } from '@services/api/endpoints/workouts';
import { Workout, CreateWorkoutDTO } from '@types/models/Workout';

// Query keys factory
export const workoutKeys = {
  all: ['workouts'] as const,
  lists: () => [...workoutKeys.all, 'list'] as const,
  list: (filters: string) => [...workoutKeys.lists(), { filters }] as const,
  details: () => [...workoutKeys.all, 'detail'] as const,
  detail: (id: string) => [...workoutKeys.details(), id] as const,
};

// Fetch workouts hook
export const useWorkouts = (filters?: string) => {
  return useQuery({
    queryKey: workoutKeys.list(filters || ''),
    queryFn: () => workoutApi.getWorkouts(filters),
    select: (data) => data.workouts,
  });
};

// Create workout mutation
export const useCreateWorkout = () => {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: (workout: CreateWorkoutDTO) => workoutApi.createWorkout(workout),
    onSuccess: (data) => {
      // Invalidate and refetch
      queryClient.invalidateQueries({ queryKey: workoutKeys.lists() });
      
      // Optimistically update specific query
      queryClient.setQueryData(workoutKeys.detail(data.id), data);
    },
    onError: (error, variables, context) => {
      // Handle error, potentially rollback optimistic updates
      console.error('Failed to create workout:', error);
    },
  });
};

// Optimistic update example
export const useUpdateWorkout = () => {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: workoutApi.updateWorkout,
    onMutate: async (updatedWorkout) => {
      // Cancel in-flight queries
      await queryClient.cancelQueries({ queryKey: workoutKeys.detail(updatedWorkout.id) });
      
      // Snapshot previous value
      const previousWorkout = queryClient.getQueryData(workoutKeys.detail(updatedWorkout.id));
      
      // Optimistically update
      queryClient.setQueryData(workoutKeys.detail(updatedWorkout.id), updatedWorkout);
      
      // Return context with snapshot
      return { previousWorkout };
    },
    onError: (err, updatedWorkout, context) => {
      // Rollback on error
      if (context?.previousWorkout) {
        queryClient.setQueryData(
          workoutKeys.detail(updatedWorkout.id),
          context.previousWorkout
        );
      }
    },
    onSettled: (data, error, variables) => {
      // Always refetch after error or success
      queryClient.invalidateQueries({ queryKey: workoutKeys.detail(variables.id) });
    },
  });
};
```

### 2.4 Zustand Store Example

```typescript
// store/useAppStore.ts
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';

interface AppState {
  // State
  isOnboarded: boolean;
  currentWorkoutId: string | null;
  activeTimer: number;
  offlineQueue: any[];
  
  // Actions
  setOnboarded: (value: boolean) => void;
  setCurrentWorkout: (id: string | null) => void;
  updateTimer: (seconds: number) => void;
  addToOfflineQueue: (action: any) => void;
  clearOfflineQueue: () => void;
}

export const useAppStore = create<AppState>()(
  persist(
    (set, get) => ({
      // Initial state
      isOnboarded: false,
      currentWorkoutId: null,
      activeTimer: 0,
      offlineQueue: [],
      
      // Actions
      setOnboarded: (value) => set({ isOnboarded: value }),
      
      setCurrentWorkout: (id) => set({ currentWorkoutId: id }),
      
      updateTimer: (seconds) => set({ activeTimer: seconds }),
      
      addToOfflineQueue: (action) => 
        set((state) => ({ 
          offlineQueue: [...state.offlineQueue, action] 
        })),
      
      clearOfflineQueue: () => set({ offlineQueue: [] }),
    }),
    {
      name: 'app-storage',
      storage: createJSONStorage(() => AsyncStorage),
      partialize: (state) => ({ 
        isOnboarded: state.isOnboarded,
        // Don't persist temporary state like timers
      }),
    }
  )
);
```

### 2.5 Context for Theme/Auth

```typescript
// store/contexts/AuthContext.tsx
import React, { createContext, useContext, useEffect, useState } from 'react';
import { supabase } from '@services/supabase/client';
import { User } from '@types/models/User';

interface AuthContextType {
  user: User | null;
  loading: boolean;
  signIn: (email: string, password: string) => Promise<void>;
  signUp: (email: string, password: string) => Promise<void>;
  signOut: () => Promise<void>;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export const AuthProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Check active session
    const checkSession = async () => {
      try {
        const { data: { session } } = await supabase.auth.getSession();
        setUser(session?.user as User | null);
      } finally {
        setLoading(false);
      }
    };

    checkSession();

    // Listen for auth changes
    const { data: { subscription } } = supabase.auth.onAuthStateChange((_event, session) => {
      setUser(session?.user as User | null);
    });

    return () => subscription.unsubscribe();
  }, []);

  const signIn = async (email: string, password: string) => {
    const { error } = await supabase.auth.signInWithPassword({ email, password });
    if (error) throw error;
  };

  const signUp = async (email: string, password: string) => {
    const { error } = await supabase.auth.signUp({ email, password });
    if (error) throw error;
  };

  const signOut = async () => {
    const { error } = await supabase.auth.signOut();
    if (error) throw error;
  };

  return (
    <AuthContext.Provider value={{ user, loading, signIn, signUp, signOut }}>
      {children}
    </AuthContext.Provider>
  );
};

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (context === undefined) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
};
```

---

## 3. Navigation

### 3.1 Navigation Setup

```typescript
// navigation/types.ts
import { NavigatorScreenParams } from '@react-navigation/native';

export type RootStackParamList = {
  Auth: NavigatorScreenParams<AuthStackParamList>;
  Main: NavigatorScreenParams<MainTabParamList>;
  Modal: { type: 'workout' | 'meal' | 'photo' };
};

export type AuthStackParamList = {
  Login: undefined;
  Signup: undefined;
  ForgotPassword: undefined;
  Onboarding: undefined;
};

export type MainTabParamList = {
  Dashboard: undefined;
  Workouts: NavigatorScreenParams<WorkoutStackParamList>;
  Nutrition: NavigatorScreenParams<NutritionStackParamList>;
  Progress: undefined;
  Profile: undefined;
};

export type WorkoutStackParamList = {
  WorkoutList: undefined;
  WorkoutDetail: { workoutId: string };
  Exercise: { exerciseId: string; workoutId?: string };
  AIGenerator: undefined;
};

export type NutritionStackParamList = {
  FoodDiary: { date?: string };
  MealDetail: { mealId: string };
  FoodSearch: undefined;
  AIAdvisor: undefined;
};
```

### 3.2 Root Navigator with Deep Linking

```typescript
// navigation/RootNavigator.tsx
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { linking } from './linking';
import { useAuth } from '@hooks/useAuth';
import AuthNavigator from './AuthNavigator';
import MainNavigator from './MainNavigator';
import { ModalScreen } from '@screens/ModalScreen';

const Stack = createNativeStackNavigator<RootStackParamList>();

export const RootNavigator: React.FC = () => {
  const { user, loading } = useAuth();

  if (loading) {
    return <SplashScreen />;
  }

  return (
    <NavigationContainer linking={linking}>
      <Stack.Navigator screenOptions={{ headerShown: false }}>
        {user ? (
          <>
            <Stack.Screen name="Main" component={MainNavigator} />
            <Stack.Group screenOptions={{ presentation: 'modal' }}>
              <Stack.Screen name="Modal" component={ModalScreen} />
            </Stack.Group>
          </>
        ) : (
          <Stack.Screen name="Auth" component={AuthNavigator} />
        )}
      </Stack.Navigator>
    </NavigationContainer>
  );
};
```

### 3.3 Deep Linking Configuration

```typescript
// navigation/linking.ts
import { LinkingOptions } from '@react-navigation/native';
import { RootStackParamList } from './types';

export const linking: LinkingOptions<RootStackParamList> = {
  prefixes: ['thecaliapp://', 'https://thecaliapp.com'],
  config: {
    screens: {
      Main: {
        screens: {
          Workouts: {
            screens: {
              WorkoutDetail: 'workout/:workoutId',
              Exercise: 'exercise/:exerciseId',
            },
          },
          Nutrition: {
            screens: {
              MealDetail: 'meal/:mealId',
            },
          },
        },
      },
      Auth: {
        screens: {
          Login: 'login',
          Signup: 'signup',
          ForgotPassword: 'reset-password',
        },
      },
    },
  },
  async getInitialURL() {
    // Handle deep link on app launch
    // Check for notifications, branch.io, etc.
    return null;
  },
  subscribe(listener) {
    // Listen to incoming links
    return () => {};
  },
};
```

---

## 4. UI & Styling

### 4.1 Design System Setup

```typescript
// styles/theme.ts
export const theme = {
  colors: {
    primary: {
      50: '#EEF2FF',
      100: '#E0E7FF',
      200: '#C7D2FE',
      300: '#A5B4FC',
      400: '#818CF8',
      500: '#6366F1',
      600: '#4F46E5',
      700: '#4338CA',
      800: '#3730A3',
      900: '#312E81',
    },
    secondary: {
      50: '#ECFDF5',
      100: '#D1FAE5',
      200: '#A7F3D0',
      300: '#6EE7B7',
      400: '#34D399',
      500: '#10B981',
      600: '#059669',
      700: '#047857',
      800: '#065F46',
      900: '#064E3B',
    },
    gray: {
      50: '#F9FAFB',
      100: '#F3F4F6',
      200: '#E5E7EB',
      300: '#D1D5DB',
      400: '#9CA3AF',
      500: '#6B7280',
      600: '#4B5563',
      700: '#374151',
      800: '#1F2937',
      900: '#111827',
    },
    error: '#EF4444',
    warning: '#F59E0B',
    success: '#10B981',
    info: '#3B82F6',
    background: '#FFFFFF',
    surface: '#F9FAFB',
    text: {
      primary: '#111827',
      secondary: '#6B7280',
      disabled: '#9CA3AF',
      inverse: '#FFFFFF',
    },
  },
  spacing: {
    xs: 4,
    sm: 8,
    md: 16,
    lg: 24,
    xl: 32,
    xxl: 48,
  },
  typography: {
    fontFamily: {
      regular: 'Inter-Regular',
      medium: 'Inter-Medium',
      semibold: 'Inter-SemiBold',
      bold: 'Inter-Bold',
    },
    fontSize: {
      xs: 12,
      sm: 14,
      md: 16,
      lg: 18,
      xl: 20,
      xxl: 24,
      xxxl: 32,
    },
    lineHeight: {
      tight: 1.2,
      normal: 1.5,
      relaxed: 1.75,
    },
  },
  borderRadius: {
    sm: 4,
    md: 8,
    lg: 12,
    xl: 16,
    full: 9999,
  },
  shadows: {
    sm: {
      shadowColor: '#000',
      shadowOffset: { width: 0, height: 1 },
      shadowOpacity: 0.05,
      shadowRadius: 2,
      elevation: 2,
    },
    md: {
      shadowColor: '#000',
      shadowOffset: { width: 0, height: 2 },
      shadowOpacity: 0.1,
      shadowRadius: 4,
      elevation: 4,
    },
    lg: {
      shadowColor: '#000',
      shadowOffset: { width: 0, height: 4 },
      shadowOpacity: 0.15,
      shadowRadius: 8,
      elevation: 8,
    },
  },
};

export type Theme = typeof theme;
```

### 4.2 Styled Components Alternative (NativeWind/Tailwind)

```typescript
// tailwind.config.js
module.exports = {
  content: ['./src/**/*.{js,jsx,ts,tsx}'],
  theme: {
    extend: {
      colors: {
        primary: '#4F46E5',
        secondary: '#10B981',
        // ... rest of colors
      },
    },
  },
  plugins: [],
};

// Component example with NativeWind
import { View, Text, Pressable } from 'react-native';
import { styled } from 'nativewind';

const StyledView = styled(View);
const StyledText = styled(Text);
const StyledPressable = styled(Pressable);

export const WorkoutCard: React.FC<{ workout: Workout }> = ({ workout }) => {
  return (
    <StyledPressable className="bg-white rounded-lg p-4 mb-3 shadow-md">
      <StyledText className="text-lg font-semibold text-gray-900">
        {workout.name}
      </StyledText>
      <StyledText className="text-sm text-gray-600 mt-1">
        {workout.duration} min • {workout.exercises.length} exercises
      </StyledText>
    </StyledPressable>
  );
};
```

### 4.3 Responsive Design Utilities

```typescript
// utils/responsive.ts
import { Dimensions, PixelRatio } from 'react-native';

const { width: SCREEN_WIDTH, height: SCREEN_HEIGHT } = Dimensions.get('window');

// Based on iPhone 14 Pro design
const baseWidth = 393;
const baseHeight = 852;

export const scale = (size: number) => (SCREEN_WIDTH / baseWidth) * size;
export const verticalScale = (size: number) => (SCREEN_HEIGHT / baseHeight) * size;
export const moderateScale = (size: number, factor = 0.5) =>
  size + (scale(size) - size) * factor;

export const isSmallDevice = SCREEN_WIDTH < 375;
export const isTablet = SCREEN_WIDTH >= 768;

export const fontSize = {
  xs: moderateScale(12),
  sm: moderateScale(14),
  md: moderateScale(16),
  lg: moderateScale(18),
  xl: moderateScale(20),
  xxl: moderateScale(24),
  xxxl: moderateScale(32),
};

export const spacing = {
  xs: moderateScale(4),
  sm: moderateScale(8),
  md: moderateScale(16),
  lg: moderateScale(24),
  xl: moderateScale(32),
  xxl: moderateScale(48),
};
```

### 4.4 Accessibility Implementation

```typescript
// components/common/Button/Button.tsx
import React from 'react';
import { Pressable, Text, ActivityIndicator, PressableProps } from 'react-native';
import { useHapticFeedback } from '@hooks/useHapticFeedback';

interface ButtonProps extends Omit<PressableProps, 'children'> {
  title: string;
  variant?: 'primary' | 'secondary' | 'outline' | 'ghost';
  size?: 'sm' | 'md' | 'lg';
  loading?: boolean;
  disabled?: boolean;
  icon?: React.ReactNode;
  fullWidth?: boolean;
}

export const Button: React.FC<ButtonProps> = ({
  title,
  variant = 'primary',
  size = 'md',
  loading = false,
  disabled = false,
  icon,
  fullWidth = false,
  onPress,
  ...props
}) => {
  const { triggerHaptic } = useHapticFeedback();
  
  const handlePress = (event: any) => {
    triggerHaptic('impactLight');
    onPress?.(event);
  };

  const isDisabled = disabled || loading;

  return (
    <Pressable
      onPress={handlePress}
      disabled={isDisabled}
      accessibilityRole="button"
      accessibilityLabel={title}
      accessibilityState={{
        disabled: isDisabled,
        busy: loading,
      }}
      accessibilityHint={props.accessibilityHint}
      style={({ pressed }) => [
        styles.base,
        styles[variant],
        styles[size],
        fullWidth && styles.fullWidth,
        isDisabled && styles.disabled,
        pressed && styles.pressed,
      ]}
      {...props}
    >
      {loading ? (
        <ActivityIndicator 
          color={variant === 'primary' ? '#FFFFFF' : '#4F46E5'} 
          accessibilityLabel="Loading"
        />
      ) : (
        <>
          {icon && <View style={styles.icon}>{icon}</View>}
          <Text 
            style={[
              styles.text,
              styles[`${variant}Text`],
              styles[`${size}Text`],
            ]}
            numberOfLines={1}
          >
            {title}
          </Text>
        </>
      )}
    </Pressable>
  );
};

const styles = StyleSheet.create({
  base: {
    flexDirection: 'row',
    alignItems: 'center',
    justifyContent: 'center',
    borderRadius: 8,
    minHeight: 44, // Minimum touch target
    paddingHorizontal: 16,
  },
  // ... rest of styles
});
```

---

## 5. API Integration

### 5.1 API Client Setup

```typescript
// services/api/client.ts
import axios, { AxiosInstance, AxiosError, AxiosRequestConfig } from 'axios';
import AsyncStorage from '@react-native-async-storage/async-storage';
import NetInfo from '@react-native-community/netinfo';
import { API_BASE_URL } from '@config/env';

class ApiClient {
  private client: AxiosInstance;
  private isRefreshing = false;
  private failedQueue: Array<{
    resolve: (value?: any) => void;
    reject: (reason?: any) => void;
  }> = [];

  constructor() {
    this.client = axios.create({
      baseURL: API_BASE_URL,
      timeout: 30000,
      headers: {
        'Content-Type': 'application/json',
      },
    });

    this.setupInterceptors();
  }

  private setupInterceptors() {
    // Request interceptor
    this.client.interceptors.request.use(
      async (config) => {
        // Add auth token
        const token = await AsyncStorage.getItem('auth_token');
        if (token) {
          config.headers.Authorization = `Bearer ${token}`;
        }

        // Add request ID for tracking
        config.headers['X-Request-ID'] = this.generateRequestId();

        // Check network connectivity
        const netInfo = await NetInfo.fetch();
        if (!netInfo.isConnected) {
          throw new Error('No internet connection');
        }

        return config;
      },
      (error) => {
        return Promise.reject(error);
      }
    );

    // Response interceptor
    this.client.interceptors.response.use(
      (response) => response,
      async (error: AxiosError) => {
        const originalRequest = error.config as AxiosRequestConfig & { _retry?: boolean };

        // Handle 401 - Token refresh
        if (error.response?.status === 401 && !originalRequest._retry) {
          if (this.isRefreshing) {
            return new Promise((resolve, reject) => {
              this.failedQueue.push({ resolve, reject });
            }).then(() => this.client(originalRequest));
          }

          originalRequest._retry = true;
          this.isRefreshing = true;

          try {
            const refreshToken = await AsyncStorage.getItem('refresh_token');
            const response = await this.refreshToken(refreshToken!);
            
            await AsyncStorage.setItem('auth_token', response.data.token);
            await AsyncStorage.setItem('refresh_token', response.data.refresh_token);

            this.processQueue(null);
            return this.client(originalRequest);
          } catch (refreshError) {
            this.processQueue(refreshError);
            // Redirect to login
            await this.logout();
            throw refreshError;
          } finally {
            this.isRefreshing = false;
          }
        }

        // Handle network errors
        if (!error.response) {
          throw new NetworkError('Network error occurred');
        }

        // Handle API errors
        throw new ApiError(
          error.response?.data?.message || 'An error occurred',
          error.response?.status || 500,
          error.response?.data
        );
      }
    );
  }

  private processQueue(error: any) {
    this.failedQueue.forEach((promise) => {
      if (error) {
        promise.reject(error);
      } else {
        promise.resolve();
      }
    });
    this.failedQueue = [];
  }

  private generateRequestId(): string {
    return `${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;
  }

  private async refreshToken(refreshToken: string) {
    return this.client.post('/auth/refresh', { refresh_token: refreshToken });
  }

  private async logout() {
    await AsyncStorage.multiRemove(['auth_token', 'refresh_token', 'user']);
    // Navigate to login screen
  }

  // HTTP methods
  async get<T>(url: string, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.get<T>(url, config);
    return response.data;
  }

  async post<T>(url: string, data?: any, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.post<T>(url, data, config);
    return response.data;
  }

  async put<T>(url: string, data?: any, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.put<T>(url, data, config);
    return response.data;
  }

  async delete<T>(url: string, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.delete<T>(url, config);
    return response.data;
  }

  async patch<T>(url: string, data?: any, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.patch<T>(url, data, config);
    return response.data;
  }
}

// Custom error classes
export class ApiError extends Error {
  constructor(
    message: string,
    public statusCode: number,
    public data?: any
  ) {
    super(message);
    this.name = 'ApiError';
  }
}

export class NetworkError extends Error {
  constructor(message: string) {
    super(message);
    this.name = 'NetworkError';
  }
}

export const apiClient = new ApiClient();
```

### 5.2 Type-Safe API Endpoints

```typescript
// services/api/endpoints/workouts.ts
import { apiClient } from '../client';
import { 
  Workout, 
  CreateWorkoutDTO, 
  UpdateWorkoutDTO,
  WorkoutListResponse,
  WorkoutFilters 
} from '@types/models/Workout';

export const workoutApi = {
  async getWorkouts(filters?: WorkoutFilters): Promise<WorkoutListResponse> {
    const params = new URLSearchParams(filters as any).toString();
    return apiClient.get<WorkoutListResponse>(`/workouts?${params}`);
  },

  async getWorkout(id: string): Promise<Workout> {
    return apiClient.get<Workout>(`/workouts/${id}`);
  },

  async createWorkout(data: CreateWorkoutDTO): Promise<Workout> {
    return apiClient.post<Workout>('/workouts', data);
  },

  async updateWorkout(id: string, data: UpdateWorkoutDTO): Promise<Workout> {
    return apiClient.patch<Workout>(`/workouts/${id}`, data);
  },

  async deleteWorkout(id: string): Promise<void> {
    return apiClient.delete<void>(`/workouts/${id}`);
  },

  async generateAIWorkout(params: {
    fitness_level: string;
    goals: string[];
    duration_minutes: number;
    equipment: string[];
  }): Promise<Workout> {
    return apiClient.post<Workout>('/ai/generate-workout', params);
  },
};
```

### 5.3 Offline Support with Queue

```typescript
// services/offline/offlineQueue.ts
import AsyncStorage from '@react-native-async-storage/async-storage';
import NetInfo from '@react-native-community/netinfo';
import { apiClient } from '@services/api/client';

interface QueuedRequest {
  id: string;
  method: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE';
  url: string;
  data?: any;
  timestamp: number;
  retryCount: number;
}

class OfflineQueue {
  private queue: QueuedRequest[] = [];
  private isProcessing = false;
  private readonly QUEUE_KEY = '@offline_queue';
  private readonly MAX_RETRIES = 3;

  constructor() {
    this.loadQueue();
    this.setupNetworkListener();
  }

  private async loadQueue() {
    try {
      const stored = await AsyncStorage.getItem(this.QUEUE_KEY);
      if (stored) {
        this.queue = JSON.parse(stored);
      }
    } catch (error) {
      console.error('Failed to load offline queue:', error);
    }
  }

  private async saveQueue() {
    try {
      await AsyncStorage.setItem(this.QUEUE_KEY, JSON.stringify(this.queue));
    } catch (error) {
      console.error('Failed to save offline queue:', error);
    }
  }

  private setupNetworkListener() {
    NetInfo.addEventListener((state) => {
      if (state.isConnected && !this.isProcessing) {
        this.processQueue();
      }
    });
  }

  async add(request: Omit<QueuedRequest, 'id' | 'timestamp' | 'retryCount'>) {
    const queuedRequest: QueuedRequest = {
      ...request,
      id: this.generateId(),
      timestamp: Date.now(),
      retryCount: 0,
    };

    this.queue.push(queuedRequest);
    await this.saveQueue();

    // Try to process immediately if online
    const netInfo = await NetInfo.fetch();
    if (netInfo.isConnected) {
      this.processQueue();
    }
  }

  private async processQueue() {
    if (this.isProcessing || this.queue.length === 0) {
      return;
    }

    this.isProcessing = true;

    while (this.queue.length > 0) {
      const request = this.queue[0];

      try {
        await this.executeRequest(request);
        this.queue.shift(); // Remove successful request
        await this.saveQueue();
      } catch (error) {
        request.retryCount++;

        if (request.retryCount >= this.MAX_RETRIES) {
          // Move to failed requests
          this.queue.shift();
          await this.handleFailedRequest(request, error);
        } else {
          // Move to end of queue for retry
          this.queue.push(this.queue.shift()!);
        }

        await this.saveQueue();
        
        // Stop processing on network error
        const netInfo = await NetInfo.fetch();
        if (!netInfo.isConnected) {
          break;
        }
      }
    }

    this.isProcessing = false;
  }

  private async executeRequest(request: QueuedRequest) {
    switch (request.method) {
      case 'GET':
        return apiClient.get(request.url);
      case 'POST':
        return apiClient.post(request.url, request.data);
      case 'PUT':
        return apiClient.put(request.url, request.data);
      case 'PATCH':
        return apiClient.patch(request.url, request.data);
      case 'DELETE':
        return apiClient.delete(request.url);
    }
  }

  private async handleFailedRequest(request: QueuedRequest, error: any) {
    // Store failed requests for manual retry or inspection
    const failedKey = '@failed_requests';
    const failed = await AsyncStorage.getItem(failedKey);
    const failedRequests = failed ? JSON.parse(failed) : [];
    
    failedRequests.push({
      ...request,
      error: error.message,
      failedAt: Date.now(),
    });

    await AsyncStorage.setItem(failedKey, JSON.stringify(failedRequests));
  }

  private generateId(): string {
    return `${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;
  }

  getQueueSize(): number {
    return this.queue.length;
  }

  async clearQueue() {
    this.queue = [];
    await this.saveQueue();
  }
}

export const offlineQueue = new OfflineQueue();
```

---

## 6. Performance Optimization

### 6.1 List Optimization

```typescript
// components/workout/WorkoutList.tsx
import React, { useCallback, useMemo } from 'react';
import { FlatList, ListRenderItem, RefreshControl } from 'react-native';
import { FlashList } from '@shopify/flash-list';
import { Workout } from '@types/models/Workout';
import { WorkoutCard } from './WorkoutCard';

interface WorkoutListProps {
  workouts: Workout[];
  onRefresh: () => void;
  refreshing: boolean;
  onLoadMore: () => void;
}

export const WorkoutList: React.FC<WorkoutListProps> = ({
  workouts,
  onRefresh,
  refreshing,
  onLoadMore,
}) => {
  // Memoize key extractor
  const keyExtractor = useCallback((item: Workout) => item.id, []);

  // Memoize render item
  const renderItem: ListRenderItem<Workout> = useCallback(
    ({ item }) => <WorkoutCard workout={item} />,
    []
  );

  // Memoize item layout for better performance
  const getItemLayout = useCallback(
    (data: any, index: number) => ({
      length: 120, // Fixed height for items
      offset: 120 * index,
      index,
    }),
    []
  );

  // Memoize list header/footer
  const ListHeaderComponent = useMemo(
    () => <WorkoutListHeader />,
    []
  );

  const ListEmptyComponent = useMemo(
    () => <EmptyState message="No workouts yet" />,
    []
  );

  // Use FlashList for better performance with large lists
  return (
    <FlashList
      data={workouts}
      renderItem={renderItem}
      keyExtractor={keyExtractor}
      estimatedItemSize={120}
      refreshControl={
        <RefreshControl refreshing={refreshing} onRefresh={onRefresh} />
      }
      onEndReached={onLoadMore}
      onEndReachedThreshold={0.5}
      ListHeaderComponent={ListHeaderComponent}
      ListEmptyComponent={ListEmptyComponent}
      removeClippedSubviews={true}
      maxToRenderPerBatch={10}
      updateCellsBatchingPeriod={50}
      initialNumToRender={10}
      windowSize={10}
      maintainVisibleContentPosition={{
        minIndexForVisible: 0,
      }}
    />
  );
};
```

### 6.2 Image Optimization

```typescript
// components/common/OptimizedImage.tsx
import React, { useState, useEffect } from 'react';
import { Image, ImageProps, View, ActivityIndicator } from 'react-native';
import FastImage from 'react-native-fast-image';

interface OptimizedImageProps extends Omit<ImageProps, 'source'> {
  source: { uri: string };
  placeholder?: string;
  fallback?: string;
  priority?: 'low' | 'normal' | 'high';
}

export const OptimizedImage: React.FC<OptimizedImageProps> = ({
  source,
  placeholder,
  fallback,
  priority = 'normal',
  style,
  ...props
}) => {
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(false);

  // Preload critical images
  useEffect(() => {
    if (priority === 'high') {
      FastImage.preload([{ uri: source.uri }]);
    }
  }, [source.uri, priority]);

  return (
    <View style={style}>
      {loading && placeholder && (
        <FastImage
          source={{ uri: placeholder }}
          style={[style, { position: 'absolute' }]}
          resizeMode={FastImage.resizeMode.cover}
        />
      )}
      
      <FastImage
        source={{
          uri: error && fallback ? fallback : source.uri,
          priority: FastImage.priority[priority],
          cache: FastImage.cacheControl.immutable,
        }}
        style={style}
        onLoadStart={() => setLoading(true)}
        onLoadEnd={() => setLoading(false)}
        onError={() => {
          setError(true);
          setLoading(false);
        }}
        {...props}
      />
      
      {loading && (
        <View style={[style, styles.loadingOverlay]}>
          <ActivityIndicator size="small" color="#6366F1" />
        </View>
      )}
    </View>
  );
};

// Image cache manager
export class ImageCacheManager {
  static async clearCache() {
    await FastImage.clearDiskCache();
    await FastImage.clearMemoryCache();
  }

  static async getCacheSize(): Promise<number> {
    // Implementation depends on platform
    return 0;
  }

  static preloadImages(urls: string[]) {
    const images = urls.map(uri => ({ uri }));
    FastImage.preload(images);
  }
}
```

### 6.3 Memoization and Performance Hooks

```typescript
// hooks/useOptimizedCallback.ts
import { useCallback, useRef, useEffect } from 'react';

/**
 * Enhanced useCallback that provides stable reference
 * and automatic cleanup for async operations
 */
export function useOptimizedCallback<T extends (...args: any[]) => any>(
  callback: T,
  deps: React.DependencyList
): T {
  const callbackRef = useRef(callback);
  const abortControllerRef = useRef<AbortController>();

  useEffect(() => {
    callbackRef.current = callback;
  }, [callback]);

  useEffect(() => {
    return () => {
      // Cleanup: abort any pending operations
      abortControllerRef.current?.abort();
    };
  }, []);

  return useCallback(
    ((...args) => {
      // Cancel previous operation
      abortControllerRef.current?.abort();
      abortControllerRef.current = new AbortController();

      const result = callbackRef.current(...args);

      // Handle async operations
      if (result instanceof Promise) {
        return result.catch((error) => {
          if (error.name !== 'AbortError') {
            throw error;
          }
        });
      }

      return result;
    }) as T,
    deps
  );
}

// hooks/useDebouncedValue.ts
export function useDebouncedValue<T>(value: T, delay: number = 500): T {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
}

// hooks/useThrottledCallback.ts
export function useThrottledCallback<T extends (...args: any[]) => any>(
  callback: T,
  delay: number = 300
): T {
  const lastRun = useRef(Date.now());
  const timeoutRef = useRef<NodeJS.Timeout>();

  return useCallback(
    ((...args) => {
      const now = Date.now();
      const timeSinceLastRun = now - lastRun.current;

      if (timeSinceLastRun >= delay) {
        lastRun.current = now;
        return callback(...args);
      } else {
        clearTimeout(timeoutRef.current);
        timeoutRef.current = setTimeout(() => {
          lastRun.current = Date.now();
          callback(...args);
        }, delay - timeSinceLastRun);
      }
    }) as T,
    [callback, delay]
  );
}
```

### 6.4 Memory Management

```typescript
// utils/memoryManagement.ts
import { InteractionManager } from 'react-native';

/**
 * Defer heavy operations until after interactions
 */
export const runAfterInteractions = (callback: () => void) => {
  InteractionManager.runAfterInteractions(callback);
};

/**
 * Batch multiple state updates
 */
export const batchUpdates = (updates: (() => void)[]) => {
  InteractionManager.runAfterInteractions(() => {
    updates.forEach(update => update());
  });
};

/**
 * Memory-aware image loading
 */
export class MemoryAwareImageLoader {
  private static loadedImages = new Set<string>();
  private static readonly MAX_CACHED_IMAGES = 50;

  static shouldLoadImage(uri: string): boolean {
    // Implement memory check logic
    const memoryUsage = this.getMemoryUsage();
    
    if (memoryUsage > 0.8) {
      this.clearOldImages();
      return false;
    }

    if (this.loadedImages.size >= this.MAX_CACHED_IMAGES) {
      this.clearOldImages();
    }

    this.loadedImages.add(uri);
    return true;
  }

  private static clearOldImages() {
    const imagesToKeep = Array.from(this.loadedImages).slice(-25);
    this.loadedImages = new Set(imagesToKeep);
  }

  private static getMemoryUsage(): number {
    // Platform-specific memory check
    return 0.5; // Placeholder
  }
}
```

---

## 7. Testing & Quality Assurance

### 7.1 Testing Setup

```typescript
// jest.config.js
module.exports = {
  preset: 'react-native',
  setupFilesAfterEnv: [
    '@testing-library/jest-native/extend-expect',
    './jest.setup.js',
  ],
  transformIgnorePatterns: [
    'node_modules/(?!(react-native|@react-native|@react-navigation)/)',
  ],
  moduleNameMapper: {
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
    '!src/**/*.stories.tsx',
    '!src/**/index.ts',
  ],
  coverageThresholds: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80,
    },
  },
};
```

### 7.2 Component Testing

```typescript
// components/common/Button/Button.test.tsx
import React from 'react';
import { render, fireEvent, waitFor } from '@testing-library/react-native';
import { Button } from './Button';

describe('Button Component', () => {
  it('renders correctly with title', () => {
    const { getByText } = render(<Button title="Click me" />);
    expect(getByText('Click me')).toBeTruthy();
  });

  it('calls onPress when pressed', () => {
    const onPress = jest.fn();
    const { getByRole } = render(
      <Button title="Click me" onPress={onPress} />
    );
    
    fireEvent.press(getByRole('button'));
    expect(onPress).toHaveBeenCalledTimes(1);
  });

  it('shows loading indicator when loading', () => {
    const { getByLabelText } = render(
      <Button title="Submit" loading={true} />
    );
    
    expect(getByLabelText('Loading')).toBeTruthy();
  });

  it('is disabled when disabled prop is true', () => {
    const onPress = jest.fn();
    const { getByRole } = render(
      <Button title="Submit" disabled={true} onPress={onPress} />
    );
    
    const button = getByRole('button');
    fireEvent.press(button);
    
    expect(onPress).not.toHaveBeenCalled();
    expect(button).toHaveAccessibilityState({ disabled: true });
  });

  it('applies correct styles for variants', () => {
    const { getByRole, rerender } = render(
      <Button title="Primary" variant="primary" />
    );
    
    let button = getByRole('button');
    expect(button).toHaveStyle({ backgroundColor: '#4F46E5' });
    
    rerender(<Button title="Secondary" variant="secondary" />);
    button = getByRole('button');
    expect(button).toHaveStyle({ backgroundColor: '#10B981' });
  });
});
```

### 7.3 Hook Testing

```typescript
// hooks/useAuth.test.ts
import { renderHook, act, waitFor } from '@testing-library/react-native';
import { useAuth } from './useAuth';
import { supabase } from '@services/supabase/client';

jest.mock('@services/supabase/client');

describe('useAuth Hook', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  it('initializes with null user when not authenticated', () => {
    const { result } = renderHook(() => useAuth());
    
    expect(result.current.user).toBeNull();
    expect(result.current.loading).toBe(true);
  });

  it('signs in user successfully', async () => {
    const mockUser = { id: '123', email: 'test@example.com' };
    (supabase.auth.signInWithPassword as jest.Mock).mockResolvedValue({
      data: { user: mockUser },
      error: null,
    });

    const { result } = renderHook(() => useAuth());

    await act(async () => {
      await result.current.signIn('test@example.com', 'password');
    });

    await waitFor(() => {
      expect(result.current.user).toEqual(mockUser);
    });
  });

  it('handles sign in error', async () => {
    const mockError = new Error('Invalid credentials');
    (supabase.auth.signInWithPassword as jest.Mock).mockResolvedValue({
      data: null,
      error: mockError,
    });

    const { result } = renderHook(() => useAuth());

    await expect(
      result.current.signIn('test@example.com', 'wrong-password')
    ).rejects.toThrow('Invalid credentials');
  });
});
```

### 7.4 Integration Testing

```typescript
// __tests__/integration/WorkoutFlow.test.tsx
import React from 'react';
import { render, fireEvent, waitFor } from '@testing-library/react-native';
import { NavigationContainer } from '@react-navigation/native';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { WorkoutScreen } from '@screens/workout/WorkoutScreen';
import { workoutApi } from '@services/api/endpoints/workouts';

jest.mock('@services/api/endpoints/workouts');

const createTestQueryClient = () =>
  new QueryClient({
    defaultOptions: {
      queries: { retry: false },
      mutations: { retry: false },
    },
  });

const AllTheProviders = ({ children }: { children: React.ReactNode }) => {
  const queryClient = createTestQueryClient();
  
  return (
    <QueryClientProvider client={queryClient}>
      <NavigationContainer>
        {children}
      </NavigationContainer>
    </QueryClientProvider>
  );
};

describe('Workout Flow Integration', () => {
  it('completes full workout creation flow', async () => {
    const mockWorkout = {
      id: '1',
      name: 'Morning Routine',
      exercises: [],
    };

    (workoutApi.createWorkout as jest.Mock).mockResolvedValue(mockWorkout);

    const { getByText, getByPlaceholderText } = render(
      <AllTheProviders>
        <WorkoutScreen />
      </AllTheProviders>
    );

    // Start workout creation
    fireEvent.press(getByText('Create Workout'));

    // Fill workout details
    fireEvent.changeText(
      getByPlaceholderText('Workout name'),
      'Morning Routine'
    );

    // Add exercises
    fireEvent.press(getByText('Add Exercise'));
    
    // Save workout
    fireEvent.press(getByText('Save Workout'));

    await waitFor(() => {
      expect(workoutApi.createWorkout).toHaveBeenCalledWith(
        expect.objectContaining({
          name: 'Morning Routine',
        })
      );
    });

    expect(getByText('Workout saved successfully')).toBeTruthy();
  });
});
```

### 7.5 E2E Testing with Detox

```typescript
// e2e/workoutFlow.e2e.ts
describe('Workout Flow E2E', () => {
  beforeAll(async () => {
    await device.launchApp();
  });

  beforeEach(async () => {
    await device.reloadReactNative();
  });

  it('should create and complete a workout', async () => {
    // Login
    await element(by.id('email-input')).typeText('test@example.com');
    await element(by.id('password-input')).typeText('password123');
    await element(by.id('login-button')).tap();

    // Navigate to workouts
    await element(by.id('tab-workouts')).tap();
    
    // Create new workout
    await element(by.id('create-workout-button')).tap();
    await element(by.id('workout-name-input')).typeText('Test Workout');
    
    // Add exercise
    await element(by.id('add-exercise-button')).tap();
    await element(by.text('Push-ups')).tap();
    
    // Set details
    await element(by.id('sets-input')).typeText('3');
    await element(by.id('reps-input')).typeText('15');
    
    // Start workout
    await element(by.id('start-workout-button')).tap();
    
    // Complete first set
    await element(by.id('complete-set-button')).tap();
    await waitFor(element(by.text('Set 1 completed')))
      .toBeVisible()
      .withTimeout(2000);
    
    // Finish workout
    await element(by.id('finish-workout-button')).tap();
    
    // Verify completion
    await expect(element(by.text('Workout completed!'))).toBeVisible();
  });
});
```

---

## 8. Security Best Practices

### 8.1 Secure Storage

```typescript
// services/security/secureStorage.ts
import * as Keychain from 'react-native-keychain';
import CryptoJS from 'crypto-js';
import { Platform } from 'react-native';

class SecureStorage {
  private readonly serviceName = 'theCaliApp';
  
  /**
   * Store sensitive data securely
   */
  async setSecureItem(key: string, value: string): Promise<void> {
    try {
      if (Platform.OS === 'ios' || Platform.OS === 'android') {
        await Keychain.setInternetCredentials(
          this.serviceName,
          key,
          value,
          {
            accessControl: Keychain.ACCESS_CONTROL.BIOMETRY_CURRENT_SET,
            accessible: Keychain.ACCESSIBLE.WHEN_UNLOCKED_THIS_DEVICE_ONLY,
          }
        );
      } else {
        // Fallback for other platforms
        const encrypted = CryptoJS.AES.encrypt(value, this.getDeviceSecret()).toString();
        await AsyncStorage.setItem(`@secure_${key}`, encrypted);
      }
    } catch (error) {
      console.error('Failed to store secure item:', error);
      throw new Error('Secure storage failed');
    }
  }

  /**
   * Retrieve sensitive data
   */
  async getSecureItem(key: string): Promise<string | null> {
    try {
      if (Platform.OS === 'ios' || Platform.OS === 'android') {
        const credentials = await Keychain.getInternetCredentials(this.serviceName);
        return credentials ? credentials.password : null;
      } else {
        const encrypted = await AsyncStorage.getItem(`@secure_${key}`);
        if (!encrypted) return null;
        
        const decrypted = CryptoJS.AES.decrypt(encrypted, this.getDeviceSecret());
        return decrypted.toString(CryptoJS.enc.Utf8);
      }
    } catch (error) {
      console.error('Failed to retrieve secure item:', error);
      return null;
    }
  }

  /**
   * Remove sensitive data
   */
  async removeSecureItem(key: string): Promise<void> {
    try {
      if (Platform.OS === 'ios' || Platform.OS === 'android') {
        await Keychain.resetInternetCredentials(this.serviceName);
      } else {
        await AsyncStorage.removeItem(`@secure_${key}`);
      }
    } catch (error) {
      console.error('Failed to remove secure item:', error);
    }
  }

  /**
   * Check if biometric authentication is available
   */
  async isBiometricAvailable(): Promise<boolean> {
    try {
      const biometryType = await Keychain.getSupportedBiometryType();
      return biometryType !== null;
    } catch (error) {
      return false;
    }
  }

  private getDeviceSecret(): string {
    // Generate a device-specific secret
    // This is a simplified example - use a more robust method in production
    return `${DeviceInfo.getUniqueId()}_${this.serviceName}`;
  }
}

export const secureStorage = new SecureStorage();
```

### 8.2 Authentication Token Management

```typescript
// services/auth/tokenManager.ts
import { secureStorage } from '@services/security/secureStorage';
import jwt_decode from 'jwt-decode';

interface TokenPayload {
  exp: number;
  sub: string;
  email: string;
}

class TokenManager {
  private readonly ACCESS_TOKEN_KEY = 'access_token';
  private readonly REFRESH_TOKEN_KEY = 'refresh_token';
  private accessToken: string | null = null;
  private tokenExpiryTimeout: NodeJS.Timeout | null = null;

  /**
   * Store tokens securely
   */
  async setTokens(accessToken: string, refreshToken: string): Promise<void> {
    await Promise.all([
      secureStorage.setSecureItem(this.ACCESS_TOKEN_KEY, accessToken),
      secureStorage.setSecureItem(this.REFRESH_TOKEN_KEY, refreshToken),
    ]);
    
    this.accessToken = accessToken;
    this.scheduleTokenRefresh(accessToken);
  }

  /**
   * Get valid access token
   */
  async getAccessToken(): Promise<string | null> {
    if (!this.accessToken) {
      this.accessToken = await secureStorage.getSecureItem(this.ACCESS_TOKEN_KEY);
    }

    if (this.accessToken && this.isTokenExpired(this.accessToken)) {
      await this.refreshAccessToken();
    }

    return this.accessToken;
  }

  /**
   * Check if token is expired
   */
  private isTokenExpired(token: string): boolean {
    try {
      const decoded = jwt_decode<TokenPayload>(token);
      const currentTime = Date.now() / 1000;
      return decoded.exp < currentTime;
    } catch {
      return true;
    }
  }

  /**
   * Schedule automatic token refresh
   */
  private scheduleTokenRefresh(token: string): void {
    if (this.tokenExpiryTimeout) {
      clearTimeout(this.tokenExpiryTimeout);
    }

    try {
      const decoded = jwt_decode<TokenPayload>(token);
      const currentTime = Date.now() / 1000;
      const timeUntilExpiry = (decoded.exp - currentTime - 60) * 1000; // Refresh 1 min before expiry

      if (timeUntilExpiry > 0) {
        this.tokenExpiryTimeout = setTimeout(() => {
          this.refreshAccessToken();
        }, timeUntilExpiry);
      }
    } catch (error) {
      console.error('Failed to schedule token refresh:', error);
    }
  }

  /**
   * Refresh access token
   */
  private async refreshAccessToken(): Promise<void> {
    try {
      const refreshToken = await secureStorage.getSecureItem(this.REFRESH_TOKEN_KEY);
      if (!refreshToken) {
        throw new Error('No refresh token available');
      }

      const response = await apiClient.post('/auth/refresh', {
        refresh_token: refreshToken,
      });

      await this.setTokens(response.access_token, response.refresh_token);
    } catch (error) {
      console.error('Token refresh failed:', error);
      await this.clearTokens();
      throw error;
    }
  }

  /**
   * Clear all tokens
   */
  async clearTokens(): Promise<void> {
    await Promise.all([
      secureStorage.removeSecureItem(this.ACCESS_TOKEN_KEY),
      secureStorage.removeSecureItem(this.REFRESH_TOKEN_KEY),
    ]);
    
    this.accessToken = null;
    
    if (this.tokenExpiryTimeout) {
      clearTimeout(this.tokenExpiryTimeout);
      this.tokenExpiryTimeout = null;
    }
  }
}

export const tokenManager = new TokenManager();
```

### 8.3 Input Validation & Sanitization

```typescript
// utils/validation.ts
import DOMPurify from 'isomorphic-dompurify';

export class ValidationUtils {
  /**
   * Validate email format
   */
  static isValidEmail(email: string): boolean {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
  }

  /**
   * Validate password strength
   */
  static validatePassword(password: string): {
    isValid: boolean;
    errors: string[];
  } {
    const errors: string[] = [];
    
    if (password.length < 8) {
      errors.push('Password must be at least 8 characters');
    }
    if (!/[A-Z]/.test(password)) {
      errors.push('Password must contain at least one uppercase letter');
    }
    if (!/[a-z]/.test(password)) {
      errors.push('Password must contain at least one lowercase letter');
    }
    if (!/[0-9]/.test(password)) {
      errors.push('Password must contain at least one number');
    }
    if (!/[!@#$%^&*]/.test(password)) {
      errors.push('Password must contain at least one special character');
    }

    return {
      isValid: errors.length === 0,
      errors,
    };
  }

  /**
   * Sanitize user input
   */
  static sanitizeInput(input: string): string {
    // Remove HTML tags and scripts
    const cleaned = DOMPurify.sanitize(input, { 
      ALLOWED_TAGS: [],
      ALLOWED_ATTR: [] 
    });
    
    // Additional sanitization
    return cleaned
      .trim()
      .replace(/[<>]/g, '') // Remove angle brackets
      .slice(0, 1000); // Limit length
  }

  /**
   * Validate and sanitize numeric input
   */
  static sanitizeNumber(input: string, options?: {
    min?: number;
    max?: number;
    allowDecimal?: boolean;
  }): number | null {
    const { min, max, allowDecimal = false } = options || {};
    
    let num = allowDecimal ? parseFloat(input) : parseInt(input, 10);
    
    if (isNaN(num)) return null;
    
    if (min !== undefined && num < min) num = min;
    if (max !== undefined && num > max) num = max;
    
    return num;
  }

  /**
   * Validate file upload
   */
  static validateFile(file: {
    uri: string;
    type?: string;
    size?: number;
  }): { isValid: boolean; error?: string } {
    const MAX_SIZE = 10 * 1024 * 1024; // 10MB
    const ALLOWED_TYPES = ['image/jpeg', 'image/png', 'image/webp'];

    if (file.size && file.size > MAX_SIZE) {
      return { isValid: false, error: 'File size exceeds 10MB' };
    }

    if (file.type && !ALLOWED_TYPES.includes(file.type)) {
      return { isValid: false, error: 'Invalid file type' };
    }

    return { isValid: true };
  }
}
```

---

## 9. Documentation & Maintainability

### 9.1 Component Documentation

```typescript
/**
 * WorkoutCard Component
 * 
 * Displays a summary card for a workout with key metrics and actions.
 * 
 * @example
 * ```tsx
 * <WorkoutCard
 *   workout={workoutData}
 *   onPress={() => navigation.navigate('WorkoutDetail', { id: workout.id })}
 *   onEdit={() => handleEdit(workout.id)}
 *   showActions={true}
 * />
 * ```
 * 
 * @component
 * @category Components/Workout
 */
export interface WorkoutCardProps {
  /**
   * The workout data to display
   */
  workout: Workout;
  
  /**
   * Callback when the card is pressed
   */
  onPress?: () => void;
  
  /**
   * Callback when edit action is triggered
   */
  onEdit?: (workoutId: string) => void;
  
  /**
   * Whether to show action buttons
   * @default false
   */
  showActions?: boolean;
  
  /**
   * Custom style overrides
   */
  style?: ViewStyle;
}

export const WorkoutCard: React.FC<WorkoutCardProps> = ({
  workout,
  onPress,
  onEdit,
  showActions = false,
  style,
}) => {
  // Component implementation
};
```

### 9.2 README Template

```markdown
# theCaliApp Mobile

## 📱 Overview
Cross-platform fitness tracking app built with React Native and TypeScript.

## 🚀 Quick Start

### Prerequisites
- Node.js >= 18
- React Native development environment
- iOS: Xcode 14+
- Android: Android Studio

### Installation
\`\`\`bash
# Install dependencies
npm install

# iOS specific
cd ios && pod install

# Start Metro bundler
npm start

# Run on iOS
npm run ios

# Run on Android
npm run android
\`\`\`

## 📁 Project Structure
\`\`\`
src/
├── components/     # Reusable UI components
├── screens/        # Screen components
├── services/       # External services (API, Auth)
├── hooks/          # Custom React hooks
├── utils/          # Utility functions
├── types/          # TypeScript definitions
└── navigation/     # Navigation configuration
\`\`\`

## 🧪 Testing
\`\`\`bash
# Run unit tests
npm test

# Run with coverage
npm run test:coverage

# Run E2E tests
npm run e2e:ios
npm run e2e:android
\`\`\`

## 📦 Build & Deploy
\`\`\`bash
# Build for production
npm run build:ios
npm run build:android

# Deploy to TestFlight/Play Console
npm run deploy:ios
npm run deploy:android
\`\`\`

## 🔧 Configuration
Environment variables are stored in `.env` files:
- `.env.development`
- `.env.staging`
- `.env.production`

## 📚 Documentation
- [API Documentation](./docs/api.md)
- [Component Library](./docs/components.md)
- [Architecture Guide](./docs/architecture.md)

## 🤝 Contributing
See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

## 📄 License
MIT
```

### 9.3 Code Style Guide

```typescript
/**
 * CODE STYLE GUIDE
 * 
 * 1. NAMING CONVENTIONS
 *    - Components: PascalCase (WorkoutCard)
 *    - Hooks: camelCase with 'use' prefix (useWorkout)
 *    - Utils: camelCase (formatDate)
 *    - Constants: UPPER_SNAKE_CASE (MAX_RETRIES)
 *    - Types/Interfaces: PascalCase (WorkoutType)
 * 
 * 2. FILE ORGANIZATION
 *    - One component per file
 *    - Related files in same folder
 *    - Index files for exports
 * 
 * 3. IMPORTS ORDER
 *    1. React/React Native
 *    2. Third-party libraries
 *    3. Internal aliases (@components, @utils)
 *    4. Relative imports
 *    5. Types
 *    6. Styles
 * 
 * 4. COMPONENT STRUCTURE
 *    1. Interface/Type definitions
 *    2. Component declaration
 *    3. Hooks
 *    4. Event handlers
 *    5. Helper functions
 *    6. Render methods
 *    7. Return JSX
 * 
 * 5. TYPESCRIPT
 *    - Explicit return types
 *    - No 'any' types
 *    - Proper null checks
 *    - Exhaustive switch cases
 */
```

---

## 10. Code Standards & Patterns

### 10.1 Error Boundary Implementation

```typescript
// components/common/ErrorBoundary.tsx
import React, { Component, ErrorInfo, ReactNode } from 'react';
import { View, Text, Button } from 'react-native';
import * as Sentry from '@sentry/react-native';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
  onError?: (error: Error, errorInfo: ErrorInfo) => void;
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
    // Log to error reporting service
    Sentry.captureException(error, {
      contexts: {
        react: {
          componentStack: errorInfo.componentStack,
        },
      },
    });

    // Call custom error handler
    this.props.onError?.(error, errorInfo);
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
```

### 10.2 Custom Hook Patterns

```typescript
// hooks/useAsyncState.ts
export function useAsyncState<T>(
  asyncFunction: () => Promise<T>,
  immediate = true
): {
  execute: () => Promise<void>;
  data: T | null;
  loading: boolean;
  error: Error | null;
} {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(immediate);
  const [error, setError] = useState<Error | null>(null);

  const execute = useCallback(async () => {
    setLoading(true);
    setError(null);
    
    try {
      const result = await asyncFunction();
      setData(result);
    } catch (err) {
      setError(err as Error);
    } finally {
      setLoading(false);
    }
  }, [asyncFunction]);

  useEffect(() => {
    if (immediate) {
      execute();
    }
  }, [execute, immediate]);

  return { execute, data, loading, error };
}
```

### 10.3 Form Management Pattern

```typescript
// hooks/useForm.ts
interface FormConfig<T> {
  initialValues: T;
  validate?: (values: T) => Partial<Record<keyof T, string>>;
  onSubmit: (values: T) => void | Promise<void>;
}

export function useForm<T extends Record<string, any>>({
  initialValues,
  validate,
  onSubmit,
}: FormConfig<T>) {
  const [values, setValues] = useState<T>(initialValues);
  const [errors, setErrors] = useState<Partial<Record<keyof T, string>>>({});
  const [touched, setTouched] = useState<Partial<Record<keyof T, boolean>>>({});
  const [isSubmitting, setIsSubmitting] = useState(false);

  const handleChange = (field: keyof T) => (value: any) => {
    setValues(prev => ({ ...prev, [field]: value }));
    
    // Clear error when user starts typing
    if (errors[field]) {
      setErrors(prev => ({ ...prev, [field]: undefined }));
    }
  };

  const handleBlur = (field: keyof T) => () => {
    setTouched(prev => ({ ...prev, [field]: true }));
    
    // Validate single field
    if (validate) {
      const fieldErrors = validate(values);
      setErrors(prev => ({ ...prev, [field]: fieldErrors[field] }));
    }
  };

  const handleSubmit = async () => {
    // Validate all fields
    if (validate) {
      const validationErrors = validate(values);
      setErrors(validationErrors);
      
      if (Object.keys(validationErrors).length > 0) {
        return;
      }
    }

    setIsSubmitting(true);
    
    try {
      await onSubmit(values);
    } finally {
      setIsSubmitting(false);
    }
  };

  const reset = () => {
    setValues(initialValues);
    setErrors({});
    setTouched({});
    setIsSubmitting(false);
  };

  return {
    values,
    errors,
    touched,
    isSubmitting,
    handleChange,
    handleBlur,
    handleSubmit,
    reset,
  };
}
```

---

## Conclusion

This comprehensive guide provides the foundation for building a maintainable, scalable, and performant React Native application. Following these best practices will ensure:

- **Code Quality**: Consistent, readable, and testable code
- **Performance**: Optimized rendering and resource usage
- **Security**: Protected user data and secure communications
- **Maintainability**: Easy to update and extend
- **Team Scalability**: Clear patterns for team collaboration

Remember to:
1. Keep dependencies updated
2. Monitor performance metrics
3. Conduct regular security audits
4. Maintain comprehensive documentation
5. Follow platform-specific guidelines

For questions or improvements to these guidelines, please submit a pull request or open an issue in the project repository.

---

*Last Updated: December 2024*  
*Version: 1.0.0*  
*Authors: theCaliApp Development Team*
