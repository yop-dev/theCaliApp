# Phase 2: Authentication System

## Overview
This phase implements the complete authentication system including Supabase integration, auth screens, secure token management, and user onboarding flow.

**Duration:** 3-4 days  
**Priority:** Critical  
**Dependencies:** Phase 0 and Phase 1 completed  

---

## 2.1 Supabase Setup

### Tasks
- [ ] Install Supabase client
- [ ] Configure Supabase project
- [ ] Set up auth tables
- [ ] Configure auth providers

### Implementation Steps

```bash
# Install Supabase dependencies
npm install @supabase/supabase-js
npm install react-native-url-polyfill
```

**src/services/supabase/client.ts:**
```typescript
import 'react-native-url-polyfill/auto';
import { createClient } from '@supabase/supabase-js';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { env } from '@config/env';

const supabaseUrl = env.SUPABASE_URL;
const supabaseAnonKey = env.SUPABASE_ANON_KEY;

export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    storage: AsyncStorage,
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: false,
  },
});
```

**src/services/supabase/auth.ts:**
```typescript
import { supabase } from './client';
import { logger } from '@services/logger';

export interface SignUpData {
  email: string;
  password: string;
  firstName?: string;
  lastName?: string;
}

export interface SignInData {
  email: string;
  password: string;
}

export class AuthService {
  async signUp({ email, password, firstName, lastName }: SignUpData) {
    try {
      // Sign up user
      const { data, error } = await supabase.auth.signUp({
        email,
        password,
        options: {
          data: {
            first_name: firstName,
            last_name: lastName,
          },
        },
      });

      if (error) throw error;

      // Create user profile
      if (data.user) {
        const { error: profileError } = await supabase
          .from('user_profiles')
          .insert([
            {
              user_id: data.user.id,
              first_name: firstName,
              last_name: lastName,
              email: email,
              created_at: new Date().toISOString(),
            },
          ]);

        if (profileError) {
          logger.error('Failed to create user profile:', profileError);
        }
      }

      return { user: data.user, session: data.session };
    } catch (error) {
      logger.error('Sign up error:', error);
      throw error;
    }
  }

  async signIn({ email, password }: SignInData) {
    try {
      const { data, error } = await supabase.auth.signInWithPassword({
        email,
        password,
      });

      if (error) throw error;

      return { user: data.user, session: data.session };
    } catch (error) {
      logger.error('Sign in error:', error);
      throw error;
    }
  }

  async signOut() {
    try {
      const { error } = await supabase.auth.signOut();
      if (error) throw error;
    } catch (error) {
      logger.error('Sign out error:', error);
      throw error;
    }
  }

  async resetPassword(email: string) {
    try {
      const { error } = await supabase.auth.resetPasswordForEmail(email, {
        redirectTo: 'thecaliapp://reset-password',
      });

      if (error) throw error;
    } catch (error) {
      logger.error('Reset password error:', error);
      throw error;
    }
  }

  async updatePassword(newPassword: string) {
    try {
      const { error } = await supabase.auth.updateUser({
        password: newPassword,
      });

      if (error) throw error;
    } catch (error) {
      logger.error('Update password error:', error);
      throw error;
    }
  }

  async getSession() {
    try {
      const { data, error } = await supabase.auth.getSession();
      if (error) throw error;
      return data.session;
    } catch (error) {
      logger.error('Get session error:', error);
      return null;
    }
  }

  async refreshSession() {
    try {
      const { data, error } = await supabase.auth.refreshSession();
      if (error) throw error;
      return data.session;
    } catch (error) {
      logger.error('Refresh session error:', error);
      return null;
    }
  }

  subscribeToAuthChanges(callback: (session: any) => void) {
    return supabase.auth.onAuthStateChange((_event, session) => {
      callback(session);
    });
  }
}

export const authService = new AuthService();
```

### Database Schema (Supabase SQL)
```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- User profiles table
CREATE TABLE IF NOT EXISTS user_profiles (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  email VARCHAR(255) UNIQUE NOT NULL,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  username VARCHAR(50) UNIQUE,
  phone VARCHAR(20),
  date_of_birth DATE,
  gender VARCHAR(20),
  height_cm INTEGER,
  weight_kg DECIMAL(5,2),
  fitness_level VARCHAR(20),
  fitness_goals TEXT[],
  profile_image_url TEXT,
  bio TEXT,
  is_onboarded BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Create indexes
CREATE INDEX idx_user_profiles_user_id ON user_profiles(user_id);
CREATE INDEX idx_user_profiles_email ON user_profiles(email);

-- Enable RLS
ALTER TABLE user_profiles ENABLE ROW LEVEL SECURITY;

-- RLS Policies
CREATE POLICY "Users can view own profile" ON user_profiles
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can update own profile" ON user_profiles
  FOR UPDATE USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own profile" ON user_profiles
  FOR INSERT WITH CHECK (auth.uid() = user_id);
```

### Testing Checklist
- [ ] Supabase client connects successfully
- [ ] Auth methods work (signup, signin, signout)
- [ ] User profile created on signup
- [ ] RLS policies work correctly

---

## 2.2 Auth Context & Hook

### Tasks
- [ ] Create AuthContext
- [ ] Implement useAuth hook
- [ ] Handle auth state persistence
- [ ] Implement session refresh

### Implementation

**src/contexts/AuthContext.tsx:**
```typescript
import React, { createContext, useContext, useEffect, useState } from 'react';
import { Session, User } from '@supabase/supabase-js';
import { authService } from '@services/supabase/auth';
import { useAppStore } from '@store/useAppStore';
import { logger } from '@services/logger';

interface AuthContextType {
  user: User | null;
  session: Session | null;
  loading: boolean;
  signIn: (email: string, password: string) => Promise<void>;
  signUp: (email: string, password: string, firstName?: string, lastName?: string) => Promise<void>;
  signOut: () => Promise<void>;
  resetPassword: (email: string) => Promise<void>;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export const AuthProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [user, setUser] = useState<User | null>(null);
  const [session, setSession] = useState<Session | null>(null);
  const [loading, setLoading] = useState(true);
  const { setAuthenticated, setUser: setStoreUser, reset } = useAppStore();

  useEffect(() => {
    // Check active session on mount
    checkSession();

    // Subscribe to auth changes
    const { data: subscription } = authService.subscribeToAuthChanges((newSession) => {
      setSession(newSession);
      setUser(newSession?.user ?? null);
      setAuthenticated(!!newSession);
      setStoreUser(newSession?.user ?? null);
    });

    return () => {
      subscription.subscription.unsubscribe();
    };
  }, []);

  const checkSession = async () => {
    try {
      const session = await authService.getSession();
      if (session) {
        setSession(session);
        setUser(session.user);
        setAuthenticated(true);
        setStoreUser(session.user);
      }
    } catch (error) {
      logger.error('Session check failed:', error);
    } finally {
      setLoading(false);
    }
  };

  const signIn = async (email: string, password: string) => {
    try {
      setLoading(true);
      const { user, session } = await authService.signIn({ email, password });
      setUser(user);
      setSession(session);
      setAuthenticated(true);
      setStoreUser(user);
    } finally {
      setLoading(false);
    }
  };

  const signUp = async (
    email: string,
    password: string,
    firstName?: string,
    lastName?: string
  ) => {
    try {
      setLoading(true);
      const { user, session } = await authService.signUp({
        email,
        password,
        firstName,
        lastName,
      });
      setUser(user);
      setSession(session);
      setAuthenticated(true);
      setStoreUser(user);
    } finally {
      setLoading(false);
    }
  };

  const signOut = async () => {
    try {
      setLoading(true);
      await authService.signOut();
      setUser(null);
      setSession(null);
      setAuthenticated(false);
      reset();
    } finally {
      setLoading(false);
    }
  };

  const resetPassword = async (email: string) => {
    await authService.resetPassword(email);
  };

  const value = {
    user,
    session,
    loading,
    signIn,
    signUp,
    signOut,
    resetPassword,
  };

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
};

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (context === undefined) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
};
```

### Testing Checklist
- [ ] AuthContext provides correct values
- [ ] useAuth hook works properly
- [ ] Session persists across app restarts
- [ ] Auth state changes trigger re-renders

---

## 2.3 Welcome & Onboarding Screens

### Tasks
- [ ] Create Welcome screen
- [ ] Build onboarding flow
- [ ] Implement progress indicators
- [ ] Add skip/complete functionality

### Implementation

**src/screens/auth/WelcomeScreen/WelcomeScreen.tsx:**
```typescript
import React from 'react';
import {
  View,
  Text,
  StyleSheet,
  Image,
  SafeAreaView,
  StatusBar,
} from 'react-native';
import { AuthStackScreenProps } from '@navigation/types';
import { Button } from '@components/common/Button';
import { colors, typography, spacing } from '@theme';

type Props = AuthStackScreenProps<'Welcome'>;

export const WelcomeScreen: React.FC<Props> = ({ navigation }) => {
  return (
    <SafeAreaView style={styles.container}>
      <StatusBar barStyle="dark-content" />
      
      <View style={styles.content}>
        <View style={styles.logoContainer}>
          <Image
            source={require('@assets/images/logo.png')}
            style={styles.logo}
            resizeMode="contain"
          />
        </View>

        <View style={styles.textContainer}>
          <Text style={styles.title}>Welcome to theCaliApp</Text>
          <Text style={styles.subtitle}>
            Your AI-powered fitness companion for home workouts and calisthenics
          </Text>
        </View>

        <View style={styles.features}>
          <FeatureItem
            icon="fitness"
            title="Personalized Workouts"
            description="AI-generated workout plans tailored to your goals"
          />
          <FeatureItem
            icon="restaurant"
            title="Nutrition Tracking"
            description="Track meals and get nutrition recommendations"
          />
          <FeatureItem
            icon="trending-up"
            title="Progress Analytics"
            description="Visualize your fitness journey with detailed insights"
          />
        </View>

        <View style={styles.buttonContainer}>
          <Button
            title="Get Started"
            onPress={() => navigation.navigate('Signup')}
            fullWidth
            size="lg"
          />
          <Button
            title="I already have an account"
            variant="ghost"
            onPress={() => navigation.navigate('Login')}
            fullWidth
            size="lg"
          />
        </View>
      </View>
    </SafeAreaView>
  );
};

const FeatureItem: React.FC<{
  icon: string;
  title: string;
  description: string;
}> = ({ icon, title, description }) => {
  return (
    <View style={styles.feature}>
      <Ionicons name={icon} size={24} color={colors.primary[600]} />
      <View style={styles.featureText}>
        <Text style={styles.featureTitle}>{title}</Text>
        <Text style={styles.featureDescription}>{description}</Text>
      </View>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: colors.white,
  },
  content: {
    flex: 1,
    paddingHorizontal: spacing.lg,
    justifyContent: 'space-between',
  },
  logoContainer: {
    alignItems: 'center',
    marginTop: spacing.xxl,
  },
  logo: {
    width: 120,
    height: 120,
  },
  textContainer: {
    alignItems: 'center',
  },
  title: {
    fontSize: typography.fontSize.xxxl,
    fontFamily: typography.fontFamily.bold,
    color: colors.gray[900],
    textAlign: 'center',
    marginBottom: spacing.md,
  },
  subtitle: {
    fontSize: typography.fontSize.lg,
    fontFamily: typography.fontFamily.regular,
    color: colors.gray[600],
    textAlign: 'center',
    lineHeight: typography.fontSize.lg * typography.lineHeight.relaxed,
  },
  features: {
    marginVertical: spacing.xl,
  },
  feature: {
    flexDirection: 'row',
    alignItems: 'center',
    marginBottom: spacing.lg,
  },
  featureText: {
    marginLeft: spacing.md,
    flex: 1,
  },
  featureTitle: {
    fontSize: typography.fontSize.md,
    fontFamily: typography.fontFamily.semibold,
    color: colors.gray[900],
    marginBottom: spacing.xxs,
  },
  featureDescription: {
    fontSize: typography.fontSize.sm,
    fontFamily: typography.fontFamily.regular,
    color: colors.gray[600],
  },
  buttonContainer: {
    marginBottom: spacing.xl,
  },
});
```

### Testing Checklist
- [ ] Welcome screen renders correctly
- [ ] Navigation to signup/login works
- [ ] Images load properly
- [ ] Responsive on different screen sizes

---

## 2.4 Login Screen

### Tasks
- [ ] Create Login screen UI
- [ ] Implement form validation
- [ ] Handle login logic
- [ ] Add error handling

### Implementation

**src/screens/auth/LoginScreen/LoginScreen.tsx:**
```typescript
import React, { useState } from 'react';
import {
  View,
  Text,
  StyleSheet,
  KeyboardAvoidingView,
  Platform,
  ScrollView,
  Alert,
} from 'react-native';
import { AuthStackScreenProps } from '@navigation/types';
import { Button } from '@components/common/Button';
import { Input } from '@components/common/Input';
import { useAuth } from '@contexts/AuthContext';
import { validateEmail } from '@utils/validation';
import { colors, typography, spacing } from '@theme';

type Props = AuthStackScreenProps<'Login'>;

export const LoginScreen: React.FC<Props> = ({ navigation }) => {
  const { signIn } = useAuth();
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [showPassword, setShowPassword] = useState(false);
  const [loading, setLoading] = useState(false);
  const [errors, setErrors] = useState<{ email?: string; password?: string }>({});

  const validateForm = (): boolean => {
    const newErrors: typeof errors = {};

    if (!email) {
      newErrors.email = 'Email is required';
    } else if (!validateEmail(email)) {
      newErrors.email = 'Invalid email address';
    }

    if (!password) {
      newErrors.password = 'Password is required';
    }

    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleLogin = async () => {
    if (!validateForm()) return;

    try {
      setLoading(true);
      await signIn(email, password);
      // Navigation handled by auth state change
    } catch (error: any) {
      Alert.alert(
        'Login Failed',
        error.message || 'Please check your credentials and try again.'
      );
    } finally {
      setLoading(false);
    }
  };

  return (
    <KeyboardAvoidingView
      style={styles.container}
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
    >
      <ScrollView
        contentContainerStyle={styles.scrollContent}
        keyboardShouldPersistTaps="handled"
      >
        <View style={styles.header}>
          <Text style={styles.title}>Welcome Back</Text>
          <Text style={styles.subtitle}>Sign in to continue your fitness journey</Text>
        </View>

        <View style={styles.form}>
          <Input
            label="Email"
            placeholder="Enter your email"
            value={email}
            onChangeText={(text) => {
              setEmail(text);
              if (errors.email) setErrors({ ...errors, email: undefined });
            }}
            keyboardType="email-address"
            autoCapitalize="none"
            autoCorrect={false}
            error={errors.email}
            leftIcon="mail-outline"
          />

          <Input
            label="Password"
            placeholder="Enter your password"
            value={password}
            onChangeText={(text) => {
              setPassword(text);
              if (errors.password) setErrors({ ...errors, password: undefined });
            }}
            secureTextEntry={!showPassword}
            error={errors.password}
            leftIcon="lock-closed-outline"
            rightIcon={showPassword ? 'eye-off-outline' : 'eye-outline'}
            onRightIconPress={() => setShowPassword(!showPassword)}
          />

          <Button
            title="Forgot Password?"
            variant="ghost"
            onPress={() => navigation.navigate('ForgotPassword')}
            style={styles.forgotButton}
          />

          <Button
            title="Sign In"
            onPress={handleLogin}
            loading={loading}
            disabled={loading}
            fullWidth
            size="lg"
          />

          <View style={styles.divider}>
            <View style={styles.dividerLine} />
            <Text style={styles.dividerText}>OR</Text>
            <View style={styles.dividerLine} />
          </View>

          <View style={styles.socialButtons}>
            <Button
              title="Continue with Google"
              variant="outline"
              fullWidth
              size="lg"
              disabled
            />
            <Button
              title="Continue with Apple"
              variant="outline"
              fullWidth
              size="lg"
              disabled
            />
          </View>

          <View style={styles.footer}>
            <Text style={styles.footerText}>Don't have an account? </Text>
            <Button
              title="Sign Up"
              variant="ghost"
              onPress={() => navigation.navigate('Signup')}
            />
          </View>
        </View>
      </ScrollView>
    </KeyboardAvoidingView>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: colors.white,
  },
  scrollContent: {
    flexGrow: 1,
    paddingHorizontal: spacing.lg,
  },
  header: {
    marginTop: spacing.xxl,
    marginBottom: spacing.xl,
  },
  title: {
    fontSize: typography.fontSize.xxxl,
    fontFamily: typography.fontFamily.bold,
    color: colors.gray[900],
    marginBottom: spacing.sm,
  },
  subtitle: {
    fontSize: typography.fontSize.lg,
    fontFamily: typography.fontFamily.regular,
    color: colors.gray[600],
  },
  form: {
    flex: 1,
  },
  forgotButton: {
    alignSelf: 'flex-end',
    marginBottom: spacing.lg,
  },
  divider: {
    flexDirection: 'row',
    alignItems: 'center',
    marginVertical: spacing.lg,
  },
  dividerLine: {
    flex: 1,
    height: 1,
    backgroundColor: colors.gray[200],
  },
  dividerText: {
    marginHorizontal: spacing.md,
    fontSize: typography.fontSize.sm,
    fontFamily: typography.fontFamily.medium,
    color: colors.gray[500],
  },
  socialButtons: {
    gap: spacing.md,
  },
  footer: {
    flexDirection: 'row',
    justifyContent: 'center',
    alignItems: 'center',
    marginTop: spacing.xl,
    marginBottom: spacing.lg,
  },
  footerText: {
    fontSize: typography.fontSize.md,
    fontFamily: typography.fontFamily.regular,
    color: colors.gray[600],
  },
});
```

### Testing Checklist
- [ ] Form validation works correctly
- [ ] Login functionality works
- [ ] Error messages display properly
- [ ] Password visibility toggle works
- [ ] Keyboard handling is smooth

---

## 2.5 Signup Screen

### Tasks
- [ ] Create Signup screen UI
- [ ] Implement multi-step form
- [ ] Add password strength indicator
- [ ] Handle account creation

### Implementation

**src/screens/auth/SignupScreen/SignupScreen.tsx:**
```typescript
import React, { useState } from 'react';
import {
  View,
  Text,
  StyleSheet,
  KeyboardAvoidingView,
  Platform,
  ScrollView,
  Alert,
} from 'react-native';
import { AuthStackScreenProps } from '@navigation/types';
import { Button } from '@components/common/Button';
import { Input } from '@components/common/Input';
import { useAuth } from '@contexts/AuthContext';
import { validateEmail, validatePassword } from '@utils/validation';
import { colors, typography, spacing } from '@theme';

type Props = AuthStackScreenProps<'Signup'>;

export const SignupScreen: React.FC<Props> = ({ navigation }) => {
  const { signUp } = useAuth();
  
  // Form state
  const [firstName, setFirstName] = useState('');
  const [lastName, setLastName] = useState('');
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [confirmPassword, setConfirmPassword] = useState('');
  const [showPassword, setShowPassword] = useState(false);
  const [acceptTerms, setAcceptTerms] = useState(false);
  const [loading, setLoading] = useState(false);
  const [errors, setErrors] = useState<Record<string, string>>({});

  const validateForm = (): boolean => {
    const newErrors: Record<string, string> = {};

    if (!firstName.trim()) {
      newErrors.firstName = 'First name is required';
    }

    if (!email) {
      newErrors.email = 'Email is required';
    } else if (!validateEmail(email)) {
      newErrors.email = 'Invalid email address';
    }

    const passwordValidation = validatePassword(password);
    if (!passwordValidation.isValid) {
      newErrors.password = passwordValidation.errors[0];
    }

    if (password !== confirmPassword) {
      newErrors.confirmPassword = 'Passwords do not match';
    }

    if (!acceptTerms) {
      newErrors.terms = 'You must accept the terms and conditions';
    }

    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSignup = async () => {
    if (!validateForm()) return;

    try {
      setLoading(true);
      await signUp(email, password, firstName, lastName);
      // Navigation handled by auth state change
    } catch (error: any) {
      Alert.alert(
        'Signup Failed',
        error.message || 'Please try again later.'
      );
    } finally {
      setLoading(false);
    }
  };

  const PasswordStrengthIndicator: React.FC = () => {
    const validation = validatePassword(password);
    const strength = password.length === 0 ? 0 : 
                    validation.errors.length > 3 ? 1 :
                    validation.errors.length > 1 ? 2 :
                    validation.errors.length === 1 ? 3 : 4;

    const strengthColors = ['', colors.error, colors.warning, colors.info, colors.success];
    const strengthLabels = ['', 'Weak', 'Fair', 'Good', 'Strong'];

    if (password.length === 0) return null;

    return (
      <View style={styles.strengthContainer}>
        <View style={styles.strengthBars}>
          {[1, 2, 3, 4].map((level) => (
            <View
              key={level}
              style={[
                styles.strengthBar,
                { backgroundColor: level <= strength ? strengthColors[strength] : colors.gray[200] }
              ]}
            />
          ))}
        </View>
        <Text style={[styles.strengthText, { color: strengthColors[strength] }]}>
          {strengthLabels[strength]}
        </Text>
      </View>
    );
  };

  return (
    <KeyboardAvoidingView
      style={styles.container}
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
    >
      <ScrollView
        contentContainerStyle={styles.scrollContent}
        keyboardShouldPersistTaps="handled"
      >
        <View style={styles.header}>
          <Text style={styles.title}>Create Account</Text>
          <Text style={styles.subtitle}>Start your fitness journey today</Text>
        </View>

        <View style={styles.form}>
          <View style={styles.nameRow}>
            <View style={styles.nameField}>
              <Input
                label="First Name"
                placeholder="John"
                value={firstName}
                onChangeText={setFirstName}
                error={errors.firstName}
                autoCapitalize="words"
              />
            </View>
            <View style={styles.nameField}>
              <Input
                label="Last Name"
                placeholder="Doe"
                value={lastName}
                onChangeText={setLastName}
                autoCapitalize="words"
              />
            </View>
          </View>

          <Input
            label="Email"
            placeholder="john.doe@example.com"
            value={email}
            onChangeText={setEmail}
            keyboardType="email-address"
            autoCapitalize="none"
            autoCorrect={false}
            error={errors.email}
            leftIcon="mail-outline"
          />

          <Input
            label="Password"
            placeholder="Create a strong password"
            value={password}
            onChangeText={setPassword}
            secureTextEntry={!showPassword}
            error={errors.password}
            leftIcon="lock-closed-outline"
            rightIcon={showPassword ? 'eye-off-outline' : 'eye-outline'}
            onRightIconPress={() => setShowPassword(!showPassword)}
          />

          <PasswordStrengthIndicator />

          <Input
            label="Confirm Password"
            placeholder="Re-enter your password"
            value={confirmPassword}
            onChangeText={setConfirmPassword}
            secureTextEntry={!showPassword}
            error={errors.confirmPassword}
            leftIcon="lock-closed-outline"
          />

          <View style={styles.termsContainer}>
            <Checkbox
              value={acceptTerms}
              onValueChange={setAcceptTerms}
            />
            <Text style={styles.termsText}>
              I agree to the{' '}
              <Text style={styles.link}>Terms of Service</Text>
              {' and '}
              <Text style={styles.link}>Privacy Policy</Text>
            </Text>
          </View>
          {errors.terms && <Text style={styles.errorText}>{errors.terms}</Text>}

          <Button
            title="Create Account"
            onPress={handleSignup}
            loading={loading}
            disabled={loading}
            fullWidth
            size="lg"
            style={styles.signupButton}
          />

          <View style={styles.footer}>
            <Text style={styles.footerText}>Already have an account? </Text>
            <Button
              title="Sign In"
              variant="ghost"
              onPress={() => navigation.navigate('Login')}
            />
          </View>
        </View>
      </ScrollView>
    </KeyboardAvoidingView>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: colors.white,
  },
  scrollContent: {
    flexGrow: 1,
    paddingHorizontal: spacing.lg,
  },
  header: {
    marginTop: spacing.xl,
    marginBottom: spacing.lg,
  },
  title: {
    fontSize: typography.fontSize.xxxl,
    fontFamily: typography.fontFamily.bold,
    color: colors.gray[900],
    marginBottom: spacing.sm,
  },
  subtitle: {
    fontSize: typography.fontSize.lg,
    fontFamily: typography.fontFamily.regular,
    color: colors.gray[600],
  },
  form: {
    flex: 1,
  },
  nameRow: {
    flexDirection: 'row',
    gap: spacing.md,
  },
  nameField: {
    flex: 1,
  },
  strengthContainer: {
    marginTop: -spacing.sm,
    marginBottom: spacing.md,
  },
  strengthBars: {
    flexDirection: 'row',
    gap: spacing.xs,
    marginBottom: spacing.xs,
  },
  strengthBar: {
    flex: 1,
    height: 4,
    borderRadius: borderRadius.sm,
  },
  strengthText: {
    fontSize: typography.fontSize.sm,
    fontFamily: typography.fontFamily.medium,
  },
  termsContainer: {
    flexDirection: 'row',
    alignItems: 'center',
    marginVertical: spacing.md,
  },
  termsText: {
    flex: 1,
    marginLeft: spacing.sm,
    fontSize: typography.fontSize.sm,
    fontFamily: typography.fontFamily.regular,
    color: colors.gray[700],
  },
  link: {
    color: colors.primary[600],
    textDecorationLine: 'underline',
  },
  errorText: {
    fontSize: typography.fontSize.sm,
    fontFamily: typography.fontFamily.regular,
    color: colors.error,
    marginTop: spacing.xs,
  },
  signupButton: {
    marginTop: spacing.lg,
  },
  footer: {
    flexDirection: 'row',
    justifyContent: 'center',
    alignItems: 'center',
    marginTop: spacing.lg,
    marginBottom: spacing.lg,
  },
  footerText: {
    fontSize: typography.fontSize.md,
    fontFamily: typography.fontFamily.regular,
    color: colors.gray[600],
  },
});
```

### Testing Checklist
- [ ] Form validation works for all fields
- [ ] Password strength indicator works
- [ ] Account creation successful
- [ ] Error handling works
- [ ] Terms checkbox required

---

## 2.6 Forgot Password Screen

### Tasks
- [ ] Create password reset UI
- [ ] Implement email validation
- [ ] Handle reset email sending
- [ ] Add success feedback

### Implementation

**src/screens/auth/ForgotPasswordScreen/ForgotPasswordScreen.tsx:**
```typescript
import React, { useState } from 'react';
import {
  View,
  Text,
  StyleSheet,
  KeyboardAvoidingView,
  Platform,
  Alert,
} from 'react-native';
import { AuthStackScreenProps } from '@navigation/types';
import { Button } from '@components/common/Button';
import { Input } from '@components/common/Input';
import { useAuth } from '@contexts/AuthContext';
import { validateEmail } from '@utils/validation';
import { colors, typography, spacing } from '@theme';

type Props = AuthStackScreenProps<'ForgotPassword'>;

export const ForgotPasswordScreen: React.FC<Props> = ({ navigation }) => {
  const { resetPassword } = useAuth();
  const [email, setEmail] = useState('');
  const [loading, setLoading] = useState(false);
  const [emailSent, setEmailSent] = useState(false);
  const [error, setError] = useState('');

  const handleResetPassword = async () => {
    if (!email) {
      setError('Email is required');
      return;
    }

    if (!validateEmail(email)) {
      setError('Invalid email address');
      return;
    }

    try {
      setLoading(true);
      setError('');
      await resetPassword(email);
      setEmailSent(true);
      Alert.alert(
        'Email Sent',
        'Check your email for password reset instructions.',
        [{ text: 'OK', onPress: () => navigation.goBack() }]
      );
    } catch (error: any) {
      setError(error.message || 'Failed to send reset email');
    } finally {
      setLoading(false);
    }
  };

  return (
    <KeyboardAvoidingView
      style={styles.container}
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
    >
      <View style={styles.content}>
        <View style={styles.header}>
          <Text style={styles.title}>Reset Password</Text>
          <Text style={styles.subtitle}>
            Enter your email address and we'll send you instructions to reset your password.
          </Text>
        </View>

        {!emailSent ? (
          <View style={styles.form}>
            <Input
              label="Email Address"
              placeholder="Enter your email"
              value={email}
              onChangeText={(text) => {
                setEmail(text);
                setError('');
              }}
              keyboardType="email-address"
              autoCapitalize="none"
              autoCorrect={false}
              error={error}
              leftIcon="mail-outline"
            />

            <Button
              title="Send Reset Email"
              onPress={handleResetPassword}
              loading={loading}
              disabled={loading}
              fullWidth
              size="lg"
            />

            <Button
              title="Back to Login"
              variant="ghost"
              onPress={() => navigation.goBack()}
              fullWidth
              style={styles.backButton}
            />
          </View>
        ) : (
          <View style={styles.successContainer}>
            <Ionicons
              name="checkmark-circle"
              size={64}
              color={colors.success}
            />
            <Text style={styles.successTitle}>Email Sent!</Text>
            <Text style={styles.successText}>
              Check your email for password reset instructions.
            </Text>
            <Button
              title="Back to Login"
              onPress={() => navigation.navigate('Login')}
              fullWidth
              size="lg"
              style={styles.successButton}
            />
          </View>
        )}
      </View>
    </KeyboardAvoidingView>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: colors.white,
  },
  content: {
    flex: 1,
    paddingHorizontal: spacing.lg,
    justifyContent: 'center',
  },
  header: {
    marginBottom: spacing.xl,
  },
  title: {
    fontSize: typography.fontSize.xxxl,
    fontFamily: typography.fontFamily.bold,
    color: colors.gray[900],
    marginBottom: spacing.md,
  },
  subtitle: {
    fontSize: typography.fontSize.lg,
    fontFamily: typography.fontFamily.regular,
    color: colors.gray[600],
    lineHeight: typography.fontSize.lg * typography.lineHeight.relaxed,
  },
  form: {
    marginBottom: spacing.xl,
  },
  backButton: {
    marginTop: spacing.lg,
  },
  successContainer: {
    alignItems: 'center',
    marginTop: spacing.xl,
  },
  successTitle: {
    fontSize: typography.fontSize.xxl,
    fontFamily: typography.fontFamily.bold,
    color: colors.gray[900],
    marginTop: spacing.lg,
    marginBottom: spacing.sm,
  },
  successText: {
    fontSize: typography.fontSize.md,
    fontFamily: typography.fontFamily.regular,
    color: colors.gray[600],
    textAlign: 'center',
    marginBottom: spacing.xl,
  },
  successButton: {
    marginTop: spacing.md,
  },
});
```

### Testing Checklist
- [ ] Email validation works
- [ ] Reset email sends successfully
- [ ] Success state displays correctly
- [ ] Navigation back to login works

---

## 2.7 Token Management & Security

### Tasks
- [ ] Implement secure token storage
- [ ] Set up token refresh mechanism
- [ ] Add biometric authentication
- [ ] Implement session timeout

### Implementation

**src/services/auth/tokenManager.ts:**
```typescript
import * as Keychain from 'react-native-keychain';
import { Platform } from 'react-native';

class TokenManager {
  private readonly ACCESS_TOKEN_KEY = 'access_token';
  private readonly REFRESH_TOKEN_KEY = 'refresh_token';
  private readonly SERVICE_NAME = 'theCaliApp';

  async storeTokens(accessToken: string, refreshToken: string): Promise<void> {
    try {
      await Keychain.setInternetCredentials(
        this.SERVICE_NAME,
        this.ACCESS_TOKEN_KEY,
        accessToken,
        {
          accessControl: Keychain.ACCESS_CONTROL.BIOMETRY_CURRENT_SET,
          accessible: Keychain.ACCESSIBLE.WHEN_UNLOCKED_THIS_DEVICE_ONLY,
        }
      );

      await Keychain.setInternetCredentials(
        `${this.SERVICE_NAME}_refresh`,
        this.REFRESH_TOKEN_KEY,
        refreshToken,
        {
          accessible: Keychain.ACCESSIBLE.WHEN_UNLOCKED_THIS_DEVICE_ONLY,
        }
      );
    } catch (error) {
      logger.error('Failed to store tokens securely:', error);
      throw error;
    }
  }

  async getAccessToken(): Promise<string | null> {
    try {
      const credentials = await Keychain.getInternetCredentials(this.SERVICE_NAME);
      return credentials ? credentials.password : null;
    } catch (error) {
      logger.error('Failed to retrieve access token:', error);
      return null;
    }
  }

  async getRefreshToken(): Promise<string | null> {
    try {
      const credentials = await Keychain.getInternetCredentials(`${this.SERVICE_NAME}_refresh`);
      return credentials ? credentials.password : null;
    } catch (error) {
      logger.error('Failed to retrieve refresh token:', error);
      return null;
    }
  }

  async clearTokens(): Promise<void> {
    try {
      await Keychain.resetInternetCredentials(this.SERVICE_NAME);
      await Keychain.resetInternetCredentials(`${this.SERVICE_NAME}_refresh`);
    } catch (error) {
      logger.error('Failed to clear tokens:', error);
    }
  }

  async isBiometricAvailable(): Promise<boolean> {
    try {
      const biometryType = await Keychain.getSupportedBiometryType();
      return biometryType !== null;
    } catch (error) {
      return false;
    }
  }

  async authenticateWithBiometric(): Promise<boolean> {
    try {
      const options = {
        authenticationPrompt: {
          title: 'Authenticate',
          subtitle: 'Access your theCaliApp account',
          description: 'Use your biometric authentication',
          cancel: 'Cancel',
        },
      };

      const credentials = await Keychain.getInternetCredentials(
        this.SERVICE_NAME,
        options
      );

      return !!credentials;
    } catch (error) {
      logger.error('Biometric authentication failed:', error);
      return false;
    }
  }
}

export const tokenManager = new TokenManager();
```

### Testing Checklist
- [ ] Tokens stored securely
- [ ] Token retrieval works
- [ ] Biometric authentication works (if available)
- [ ] Token clearing works on logout

---

## 2.8 Testing Authentication Flow

### Tasks
- [ ] Test signup flow
- [ ] Test login flow
- [ ] Test password reset
- [ ] Test session persistence
- [ ] Test error scenarios

### Implementation

**__tests__/auth/LoginScreen.test.tsx:**
```typescript
import React from 'react';
import { render, fireEvent, waitFor } from '@testing-library/react-native';
import { LoginScreen } from '@screens/auth/LoginScreen';
import { AuthProvider } from '@contexts/AuthContext';
import { NavigationContainer } from '@react-navigation/native';

const MockedLoginScreen = () => (
  <NavigationContainer>
    <AuthProvider>
      <LoginScreen />
    </AuthProvider>
  </NavigationContainer>
);

describe('LoginScreen', () => {
  it('renders correctly', () => {
    const { getByText, getByPlaceholderText } = render(<MockedLoginScreen />);
    
    expect(getByText('Welcome Back')).toBeTruthy();
    expect(getByPlaceholderText('Enter your email')).toBeTruthy();
    expect(getByPlaceholderText('Enter your password')).toBeTruthy();
  });

  it('validates email format', async () => {
    const { getByPlaceholderText, getByText } = render(<MockedLoginScreen />);
    
    const emailInput = getByPlaceholderText('Enter your email');
    const loginButton = getByText('Sign In');
    
    fireEvent.changeText(emailInput, 'invalid-email');
    fireEvent.press(loginButton);
    
    await waitFor(() => {
      expect(getByText('Invalid email address')).toBeTruthy();
    });
  });

  it('requires password', async () => {
    const { getByPlaceholderText, getByText } = render(<MockedLoginScreen />);
    
    const emailInput = getByPlaceholderText('Enter your email');
    const loginButton = getByText('Sign In');
    
    fireEvent.changeText(emailInput, 'test@example.com');
    fireEvent.press(loginButton);
    
    await waitFor(() => {
      expect(getByText('Password is required')).toBeTruthy();
    });
  });

  it('toggles password visibility', () => {
    const { getByPlaceholderText, getByTestId } = render(<MockedLoginScreen />);
    
    const passwordInput = getByPlaceholderText('Enter your password');
    const toggleButton = getByTestId('password-toggle');
    
    expect(passwordInput.props.secureTextEntry).toBe(true);
    
    fireEvent.press(toggleButton);
    expect(passwordInput.props.secureTextEntry).toBe(false);
  });
});
```

### Testing Checklist
- [ ] All auth screens render correctly
- [ ] Form validation works
- [ ] API calls are made correctly
- [ ] Error states handled properly
- [ ] Navigation works as expected

---

## Verification & Sign-off

### Final Checklist
- [ ] Supabase integration complete
- [ ] Auth screens implemented
- [ ] Form validation working
- [ ] Token management secure
- [ ] Password reset functional
- [ ] Session persistence working
- [ ] Error handling complete
- [ ] All tests passing

### Success Metrics
- Users can sign up successfully
- Users can log in and out
- Sessions persist across app restarts
- Password reset emails sent
- Tokens stored securely
- No authentication errors

### Next Phase
Once all items are checked, proceed to Phase 3: User Profile & Settings

---

## Notes
- Test with real Supabase project
- Verify email delivery works
- Test on both iOS and Android
- Check biometric authentication on devices

**Phase Completed Date:** ___________  
**Signed Off By:** ___________
