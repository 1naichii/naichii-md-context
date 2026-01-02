# React Native UX Laws - Implementation Guide
## 23 Essential UX Principles for Mobile App Development

> **Purpose**: This guide provides AI with detailed implementation rules for creating user-friendly React Native mobile apps based on established UX laws and psychological principles.
>
> **Source**: Based on Laws of UX from UXtweak, adapted for React Native mobile development
>
> **Platform Coverage**: iOS 12.4+, Android 5.0 (API 21)+

---

# TABLE OF CONTENTS

1. [Component-Specific UX Rules](#component-specific-ux-rules)
2. [Platform-Specific Guidelines](#platform-specific-guidelines)
3. [Touch & Gesture Guidelines](#touch--gesture-guidelines)
4. [Layout & Spacing](#layout--spacing)
5. [Typography](#typography)
6. [Color System](#color-system)
7. [Forms & Input](#forms--input)
8. [Navigation Patterns](#navigation-patterns)
9. [Performance Rules](#performance-rules)
10. [Accessibility](#accessibility)
11. [State Management](#state-management)
12. [Mobile-Specific Considerations](#mobile-specific-considerations)

---

## COMPONENT-SPECIFIC UX RULES

### View Component - Layout Foundation

**Fitt's Law + Law of Proximity Application:**

```javascript
import {View, StyleSheet} from 'react-native';

// Group related elements with proper spacing
const Card = ({children}) => (
  <View style={styles.card}>
    {children}
  </View>
);

const styles = StyleSheet.create({
  card: {
    // Proximity: Group related items
    padding: 16, // Medium gap for internal grouping
    margin: 12, // Larger gap for separation from other cards
    borderRadius: 12, // Consistent border-radius (Law of Similarity)
    backgroundColor: '#fff',
    // Shadow for depth (Aesthetic-Usability Effect)
    shadowColor: '#000',
    shadowOffset: {width: 0, height: 2},
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3, // Android
  },
});
```

---

### Text Component - Readability Hierarchy

**Miller's Law + Serial Position Effect:**

```javascript
import {Text, StyleSheet} from 'react-native';

const Typography = () => (
  <View>
    {/* Serial Position: Important info first */}
    <Text style={styles.heading}>
      Primary Heading (Remembered first)
    </Text>

    {/* Chunking: Break into 3-5 items per section */}
    <Text style={styles.body}>
      Body text in readable chunks. Keep lines to 40-60 characters
      for optimal readability on mobile devices.
    </Text>

    <Text style={styles.caption}>
      Supporting context (Remembered last)
    </Text>
  </View>
);

const styles = StyleSheet.create({
  heading: {
    fontSize: 24, // Hierarchy through size
    fontWeight: '700',
    color: '#1a1a1a',
    marginBottom: 8, // Proximity to related content
  },
  body: {
    fontSize: 16, // Readable base size
    lineHeight: 24, // 1.5 line height for readability
    color: '#333333',
    marginBottom: 12,
  },
  caption: {
    fontSize: 14,
    color: '#666666', // Visual hierarchy through color
  },
});
```

---

### TouchableOpacity/Pressable - Interactive Elements

**Fitt's Law + Von Restorff Effect:**

```javascript
import {Pressable, Text, StyleSheet} from 'react-native';

// Fitt's Law: Minimum 44×44px touch target
const Button = ({onPress, title, variant = 'primary'}) => (
  <Pressable
    style={({pressed}) => [
      styles.button,
      styles[variant],
      pressed && styles.pressed, // Immediate feedback (Doherty Threshold)
    ]}
    onPress={onPress}
    android_ripple={{color: 'rgba(255, 255, 255, 0.3)'}}
    accessibilityRole="button"
    accessibilityLabel={title}>
    {({pressed}) => (
      <Text style={[styles.buttonText, styles[`${variant}Text`]]}>
        {pressed ? 'Pressed!' : title}
      </Text>
    )}
  </Pressable>
);

const styles = StyleSheet.create({
  button: {
    // Fitt's Law: Minimum touch target
    minHeight: 48, // Android Material Design
    minWidth: 48,
    paddingHorizontal: 24,
    paddingVertical: 12,
    borderRadius: 8,
    alignItems: 'center',
    justifyContent: 'center',
    marginVertical: 8,
  },
  primary: {
    backgroundColor: '#2196f3', // Von Restorff: Stand out
  },
  secondary: {
    backgroundColor: 'transparent',
    borderWidth: 2,
    borderColor: '#2196f3',
  },
  pressed: {
    opacity: 0.8,
    transform: [{scale: 0.98}], // Visual feedback
  },
  buttonText: {
    fontSize: 16,
    fontWeight: '600',
    color: '#fff',
  },
  secondaryText: {
    color: '#2196f3',
  },
});
```

---

### FlatList - Performance & UX

**Miller's Law + Hick's Law + Doherty Threshold:**

```javascript
import {FlatList, View, Text, StyleSheet, RefreshControl} from 'react-native';

const ProductList = ({products, onRefresh, refreshing}) => {
  // Miller's Law: Show 7-10 items initially (chunking)
  const renderItem = ({item}) => (
    <ProductCard product={item} />
  );

  // Hick's Law: Limit options, use filters
  const ListHeader = () => (
    <View style={styles.filterBar}>
      <FilterChips />
    </View>
  );

  return (
    <FlatList
      data={products}
      renderItem={renderItem}
      keyExtractor={item => item.id}
      // Performance: getItemLayout for smooth scrolling
      getItemLayout={(data, index) => ({
        length: 200, // Estimated item height
        offset: 200 * index,
        index,
      })}
      // Doherty Threshold: Visual feedback within 400ms
      initialNumToRender={10} // Show initial items quickly
      maxToRenderPerBatch={10} // Render in batches
      windowSize={5} // Keep reasonable window
      // Pull to refresh
      refreshControl={
        <RefreshControl
          refreshing={refreshing}
          onRefresh={onRefresh}
          tintColor="#2196f3"
        />
      }
      // Goal Gradient: Show progress
      onEndReached={({distanceFromEnd}) => {
        if (distanceFromEnd < 500) {
          loadMoreProducts();
        }
      }}
      onEndReachedThreshold={0.5}
      ListHeaderComponent={ListHeader}
      ListEmptyComponent={
        <View style={styles.empty}>
          <Text style={styles.emptyText}>No products found</Text>
          <Text style={styles.emptyHint}>Try adjusting your filters</Text>
        </View>
      }
      contentContainerStyle={styles.listContent}
    />
  );
};

const styles = StyleSheet.create({
  listContent: {
    padding: 16,
  },
  filterBar: {
    marginBottom: 16,
  },
  empty: {
    padding: 48,
    alignItems: 'center',
  },
  emptyText: {
    fontSize: 18,
    fontWeight: '600',
    marginBottom: 8,
  },
  emptyHint: {
    fontSize: 14,
    color: '#666',
  },
});
```

---

### TextInput - Form UX

**Tesler's Law + Postel's Law + Cognitive Load:**

```javascript
import {TextInput, View, Text, StyleSheet} from 'react-native';

const FormInput = ({
  label,
  value,
  onChangeText,
  placeholder,
  error,
  helperText,
  keyboardType = 'default',
  secureTextEntry = false,
}) => (
  <View style={styles.inputContainer}>
    {/* Law of Proximity: Label close to input */}
    <Text style={styles.label}>{label}</Text>

    <TextInput
      style={[styles.input, error && styles.inputError]}
      value={value}
      onChangeText={onChangeText}
      placeholder={placeholder}
      // Postel's Law: Accept various formats
      autoCapitalize="none"
      autoCorrect={false}
      keyboardType={keyboardType}
      secureTextEntry={secureTextEntry}
      // Tesler's Law: Smart defaults
      placeholderTextColor="#999"
      // Cognitive Load: Clear helper text
      accessibilityLabel={label}
      accessibilityHint={helperText}
    />

    {/* Show error or helper, not both */}
    {error ? (
      <Text style={styles.errorText}>{error}</Text>
    ) : helperText ? (
      <Text style={styles.helperText}>{helperText}</Text>
    ) : null}
  </View>
);

const styles = StyleSheet.create({
  inputContainer: {
    marginBottom: 20, // Spacing between fields
  },
  label: {
    fontSize: 14,
    fontWeight: '600',
    color: '#333',
    marginBottom: 8, // Proximity: Close to input
  },
  input: {
    // Fitt's Law: Touch-friendly height
    height: 48,
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 8,
    paddingHorizontal: 16,
    fontSize: 16, // Prevents iOS zoom
    backgroundColor: '#fff',
  },
  inputError: {
    borderColor: '#ef4444', // Error state color
    borderWidth: 2,
  },
  errorText: {
    fontSize: 12,
    color: '#ef4444',
    marginTop: 4,
  },
  helperText: {
    fontSize: 12,
    color: '#666',
    marginTop: 4,
  },
});
```

---

### Modal - Focus & Attention

**Von Restorff Effect + Peak-End Rule:**

```javascript
import {Modal, View, Text, Pressable, StyleSheet} from 'react-native';

const AppModal = ({
  visible,
  onRequestClose,
  title,
  children,
  primaryAction,
  secondaryAction,
}) => (
  <Modal
    visible={visible}
    onRequestClose={onRequestClose}
    animationType="fade"
    transparent
    statusBarTranslucent>
    <View style={styles.overlay}>
      <View style={styles.modalContent}>
        {/* Serial Position: Title first (remembered) */}
        <Text style={styles.modalTitle}>{title}</Text>

        {/* Main content */}
        <View style={styles.modalBody}>{children}</View>

        {/* Peak-End Rule: End on positive note */}
        <View style={styles.modalActions}>
          {secondaryAction && (
            <Pressable
              style={styles.secondaryButton}
              onPress={secondaryAction.onPress}>
              <Text style={styles.secondaryButtonText}>
                {secondaryAction.label}
              </Text>
            </Pressable>
          )}

          <Pressable
            style={styles.primaryButton}
            onPress={primaryAction.onPress}>
            <Text style={styles.primaryButtonText}>
              {primaryAction.label}
            </Text>
          </Pressable>
        </View>
      </View>
    </View>
  </Modal>
);

const styles = StyleSheet.create({
  overlay: {
    flex: 1,
    backgroundColor: 'rgba(0, 0, 0, 0.5)', // Semi-transparent
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
  },
  modalContent: {
    backgroundColor: '#fff',
    borderRadius: 16,
    width: '100%',
    maxWidth: 400,
    padding: 24,
    // Von Restorff: Stand out from background
    shadowColor: '#000',
    shadowOffset: {width: 0, height: 4},
    shadowOpacity: 0.25,
    shadowRadius: 8,
    elevation: 8,
  },
  modalTitle: {
    fontSize: 20,
    fontWeight: '700',
    marginBottom: 16,
  },
  modalBody: {
    marginBottom: 24,
  },
  modalActions: {
    flexDirection: 'row',
    gap: 12,
    // Peak-End: End with clear actions
  },
  primaryButton: {
    flex: 1,
    height: 48,
    backgroundColor: '#2196f3',
    borderRadius: 8,
    alignItems: 'center',
    justifyContent: 'center',
  },
  primaryButtonText: {
    color: '#fff',
    fontSize: 16,
    fontWeight: '600',
  },
  secondaryButton: {
    flex: 1,
    height: 48,
    backgroundColor: 'transparent',
    borderRadius: 8,
    alignItems: 'center',
    justifyContent: 'center',
  },
  secondaryButtonText: {
    color: '#666',
    fontSize: 16,
    fontWeight: '600',
  },
});
```

---

## PLATFORM-SPECIFIC GUIDELINES

### iOS vs Android Conventions (Jakob's Law)

**Navigation Patterns:**

```javascript
import {Platform, StyleSheet} from 'react-native';

// Platform-specific navigation header styles
const headerStyles = Platform.select({
  ios: {
    // iOS: Large title, centered
    titleFontSize: 34,
    titleAlign: 'center',
    backgroundColor: '#f8f8f8',
    borderBottomWidth: StyleSheet.hairlineWidth,
    borderBottomColor: '#c8c7cc',
  },
  android: {
    // Android: Smaller, left-aligned with elevation
    titleFontSize: 20,
    titleAlign: 'left',
    backgroundColor: '#fff',
    elevation: 4,
  },
});

// Platform-specific back button behavior
const BackButton = ({onPress}) => {
  const iconName = Platform.select({
    ios: 'chevron-left',
    android: 'arrow-back',
  });

  return <IconButton iconName={iconName} onPress={onPress} />;
};
```

**Tab Bar Position:**

```javascript
// Jakob's Law: Follow platform conventions
const TabBar = Platform.select({
  ios: () => require('./components/BottomTabBar').default, // iOS: Bottom
  android: () => require('./components/BottomTabBar').default, // Android: Bottom (Material 3)
})();
```

---

### Platform-Specific Components

```javascript
import {Platform, Switch, ActivityIndicator} from 'react-native';

// Platform-aware toggle component
const Toggle = ({value, onValueChange, ...props}) => (
  <Switch
    value={value}
    onValueChange={onValueChange}
    trackColor={{false: '#767577', true: '#2196f3'}}
    thumbColor={value ? '#fff' : '#f4f3f4'}
    ios_backgroundColor="#3e3e3e"
    {...props}
  />
);

// Platform-aware loading indicator
const LoadingSpinner = () => (
  <ActivityIndicator
    size="large"
    color={Platform.select({
      ios: '#2196f3',
      android: '#2196f3',
    })}
    style={{padding: 20}}
  />
);
```

---

## TOUCH & GESTURE GUIDELINES

### Touch Target Sizes (Fitt's Law)

```javascript
import {StyleSheet} from 'react-native';

const styles = StyleSheet.create({
  // Touch targets: Minimum 44×44px (iOS) or 48×48px (Android)
  touchable: {
    minHeight: Platform.select({
      ios: 44,
      android: 48,
    }),
    minWidth: Platform.select({
      ios: 44,
      android: 48,
    }),
    justifyContent: 'center',
    alignItems: 'center',
  },

  // Icon buttons: Expand touch area
  iconButton: {
    width: 48,
    height: 48,
    alignItems: 'center',
    justifyContent: 'center',
    // Icon may be smaller, but touch area is full size
  },

  // Spacing between touch targets: 8px minimum
  buttonGroup: {
    flexDirection: 'row',
    gap: 8,
  },
});
```

### Gesture Feedback (Doherty Threshold)

```javascript
import {Pressable, Animated} from 'react-native';

const GestureButton = ({children, onPress}) => {
  const scaleAnim = useRef(new Animated.Value(1)).current;

  const handlePressIn = () => {
    // Immediate feedback: < 100ms
    Animated.spring(scaleAnim, {
      toValue: 0.95,
      useNativeDriver: true,
    }).start();
  };

  const handlePressOut = () => {
    Animated.spring(scaleAnim, {
      toValue: 1,
      friction: 3,
      tension: 40,
      useNativeDriver: true,
    }).start();
  };

  return (
    <Pressable
      onPressIn={handlePressIn}
      onPressOut={handlePressOut}
      onPress={onPress}>
      <Animated.View style={{transform: [{scale: scaleAnim}]}}>
        {children}
      </Animated.View>
    </Pressable>
  );
};
```

---

## LAYOUT & SPACING

### Grid System for Mobile

```javascript
import {View, StyleSheet, Dimensions} from 'react-native';

const {width} = Dimensions.get('window');

// 4-column grid for mobile
const gridStyles = StyleSheet.create({
  container: {
    padding: 16,
  },

  row: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    marginHorizontal: -6, // Negative margin for gap
  },

  // Full width
  col12: {
    width: '100%',
    paddingHorizontal: 6,
  },

  // Half width
  col6: {
    width: '50%',
    paddingHorizontal: 6,
  },

  // Third width
  col4: {
    width: '33.33%',
    paddingHorizontal: 6,
  },

  // Quarter width
  col3: {
    width: '25%',
    paddingHorizontal: 6,
  },
});
```

### Spacing Scale (Law of Proximity)

```javascript
// Consistent spacing scale: 4px base
const spacing = {
  xs: 4,
  sm: 8,
  md: 12,
  lg: 16,
  xl: 24,
  xxl: 32,
  xxxl: 48,
};

const styles = StyleSheet.create({
  // Law of Proximity: Related items closer
  card: {
    padding: spacing.lg,
    marginBottom: spacing.md,
  },

  // Grouped items: Small gap
  buttonGroup: {
    gap: spacing.sm,
  },

  // Separate sections: Large gap
  section: {
    marginBottom: spacing.xxl,
  },
});
```

---

## TYPOGRAPHY

### Type Scale (Miller's Law)

```javascript
import {StyleSheet, Platform} from 'react-native';

const typography = StyleSheet.create({
  // Display: Large, attention-grabbing
  displayLarge: {
    fontSize: 57,
    lineHeight: 64,
    fontWeight: '400',
  },

  // Headline: Page titles
  headlineLarge: {
    fontSize: 32,
    lineHeight: 40,
    fontWeight: '400',
  },

  // Title: Section headers
  titleLarge: {
    fontSize: 22,
    lineHeight: 28,
    fontWeight: '400',
  },

  // Body: Main content
  bodyLarge: {
    fontSize: 16,
    lineHeight: 24,
    fontWeight: '400',
    letterSpacing: 0.5,
  },

  // Label: Form labels, buttons
  labelLarge: {
    fontSize: 14,
    lineHeight: 20,
    fontWeight: '500',
    letterSpacing: 0.1,
  },

  // Caption: Supporting text
  bodySmall: {
    fontSize: 12,
    lineHeight: 16,
    fontWeight: '400',
    letterSpacing: 0.4,
  },
});

// Platform-specific font adjustments
const platformTypography = Platform.select({
  ios: {
    fontFamily: 'SF Pro Text', // System font
  },
  android: {
    fontFamily: 'Roboto', // System font
  },
});
```

---

## COLOR SYSTEM

### Color Palette (Law of Similarity)

```javascript
import {StyleSheet} from 'react-native';

const colors = {
  primary: {
    main: '#2196f3',
    light: '#64b5f6',
    dark: '#1976d2',
    contrastText: '#fff',
  },
  secondary: {
    main: '#ff9800',
    light: '#ffb74d',
    dark: '#f57c00',
    contrastText: '#fff',
  },
  error: {
    main: '#ef4444',
    light: '#f87171',
    dark: '#dc2626',
  },
  success: {
    main: '#10b981',
    light: '#34d399',
    dark: '#059669',
  },
  warning: {
    main: '#f59e0b',
    light: '#fbbf24',
    dark: '#d97706',
  },
  neutral: {
    50: '#fafafa',
    100: '#f5f5f5',
    200: '#eeeeee',
    300: '#e0e0e0',
    400: '#bdbdbd',
    500: '#9e9e9e',
    600: '#757575',
    700: '#616161',
    800: '#424242',
    900: '#212121',
  },
};

const colorStyles = StyleSheet.create({
  // Semantic color usage
  primaryButton: {
    backgroundColor: colors.primary.main,
  },
  errorText: {
    color: colors.error.main,
  },
  successBackground: {
    backgroundColor: colors.success.main,
  },
  warningBorder: {
    borderColor: colors.warning.main,
    borderWidth: 1,
  },
});
```

---

## FORMS & INPUT

### Multi-Step Form (Goal Gradient Effect)

```javascript
import {View, Text, StyleSheet} from 'react-native';

const ProgressSteps = ({current, total}) => (
  <View style={styles.progressContainer}>
    {/* Goal Gradient: Visualize progress */}
    <View style={styles.progressBar}>
      <View
        style={[
          styles.progressFill,
          {width: `${(current / total) * 100}%`},
        ]}
      />
    </View>

    <View style={styles.stepLabels}>
      {Array.from({length: total}, (_, i) => (
        <View key={i} style={styles.step}>
          <View
            style={[
              styles.stepCircle,
              i < current && styles.stepCompleted,
              i === current && styles.stepCurrent,
            ]}>
            <Text
              style={[
                styles.stepNumber,
                i < current && styles.stepNumberCompleted,
              ]}>
              {i + 1}
            </Text>
          </View>
        </View>
      ))}
    </View>

    <Text style={styles.progressText}>
      Step {current} of {total}
    </Text>
  </View>
);

const styles = StyleSheet.create({
  progressContainer: {
    padding: 20,
    backgroundColor: '#f5f5f5',
  },
  progressBar: {
    height: 4,
    backgroundColor: '#e0e0e0',
    borderRadius: 2,
    overflow: 'hidden',
    marginBottom: 16,
  },
  progressFill: {
    height: '100%',
    backgroundColor: '#2196f3',
  },
  stepLabels: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    marginBottom: 8,
  },
  step: {
    alignItems: 'center',
  },
  stepCircle: {
    width: 32,
    height: 32,
    borderRadius: 16,
    backgroundColor: '#e0e0e0',
    alignItems: 'center',
    justifyContent: 'center',
  },
  stepCompleted: {
    backgroundColor: '#2196f3',
  },
  stepCurrent: {
    borderWidth: 2,
    borderColor: '#2196f3',
  },
  stepNumber: {
    fontSize: 14,
    fontWeight: '600',
    color: '#666',
  },
  stepNumberCompleted: {
    color: '#fff',
  },
  progressText: {
    fontSize: 12,
    color: '#666',
    textAlign: 'center',
  },
});
```

---

## NAVIGATION PATTERNS

### Bottom Tab Navigation (Jakob's Law)

```javascript
import {View, Text, StyleSheet, Pressable} from 'react-native';

// Miller's Law: Maximum 5 items
const TabBar = ({state, descriptors, navigation}) => (
  <View style={styles.tabBar}>
    {state.routes.map((route, index) => {
      const {options} = descriptors[route.key];
      const label = options.tabBarLabel || route.name;
      const isFocused = state.index === index;

      const onPress = () => {
        const event = navigation.emit({
          type: 'tabPress',
          target: route.key,
          canPreventDefault: true,
        });

        if (!isFocused && !event.defaultPrevented) {
          navigation.navigate(route.name);
        }
      };

      return (
        <Pressable
          key={route.key}
          style={styles.tab}
          onPress={onPress}
          accessibilityRole="button"
          accessibilityState={{selected: isFocused}}
          accessibilityLabel={options.tabBarAccessibilityLabel}>
          {/* Von Restorff: Highlight active tab */}
          {options.tabBarIcon &&
            options.tabBarIcon({focused: isFocused, color: isFocused ? '#2196f3' : '#666'})}
          <Text style={[styles.tabLabel, isFocused && styles.tabLabelActive]}>
            {label}
          </Text>
        </Pressable>
      );
    })}
  </View>
);

const styles = StyleSheet.create({
  tabBar: {
    flexDirection: 'row',
    backgroundColor: '#fff',
    borderTopWidth: 1,
    borderTopColor: '#e0e0e0',
    height: 60,
    paddingBottom: 8, // Account for safe area
  },
  tab: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    // Fitt's Law: Full touch target
    minHeight: 44,
  },
  tabLabel: {
    fontSize: 12,
    color: '#666',
    marginTop: 4,
  },
  tabLabelActive: {
    color: '#2196f3',
    fontWeight: '600',
  },
});
```

### Stack Navigation Headers

```javascript
import {StyleSheet, Platform} from 'react-native';

const headerStyles = StyleSheet.create({
  header: {
    height: Platform.select({
      ios: 44,
      android: 56,
    }),
    backgroundColor: '#fff',
    borderBottomWidth: StyleSheet.hairlineWidth,
    borderBottomColor: '#e0e0e0',
    // Law of Proximity: Group header items
    paddingHorizontal: 16,
    alignItems: 'center',
  },

  headerTitle: {
    fontSize: Platform.select({
      ios: 17,
      android: 20,
    }),
    fontWeight: '600',
  },

  headerLeft: {
    position: 'absolute',
    left: 16,
    bottom: 0,
  },

  headerRight: {
    position: 'absolute',
    right: 16,
    bottom: 0,
  },
});
```

---

## PERFORMANCE RULES

### Doherty Threshold Compliance

```javascript
import {FastImage, ActivityIndicator, View} from 'react-native-fast-image';

// Fast image loading with feedback
const OptimizedImage = ({source, style}) => {
  const [loading, setLoading] = useState(true);

  return (
    <View>
      {/* Doherty Threshold: Show placeholder within 100ms */}
      {loading && (
        <View style={[style, styles.placeholder]}>
          <ActivityIndicator size="small" />
        </View>
      )}

      <FastImage
        source={source}
        style={style}
        resizeMode={FastImage.resizeMode.cover}
        onLoadEnd={() => setLoading(false)}
        // Progressive loading for large images
        progressiveLoadingEnabled
      />
    </View>
  );
};

// List optimization
const OptimizedList = ({data, renderItem}) => (
  <FlatList
    data={data}
    renderItem={renderItem}
    removeClippedSubviews={true} // Unmount off-screen items
    maxToRenderPerBatch={10} // Render in batches
    updateCellsBatchingPeriod={50} // Batch updates
    initialNumToRender={10} // Initial items
    windowSize={21} // 10 items above, 10 below
    // Doherty Threshold: Smooth scrolling
    decelerationRate="normal"
    scrollEventThrottle={16} // 60fps updates
  />
);
```

---

## ACCESSIBILITY

### Screen Reader Support

```javascript
import {View, Text, Pressable, AccessibilityInfo} from 'react-native';

const AccessibleButton = ({onPress, label, hint, children}) => (
  <Pressable
    onPress={onPress}
    accessibilityRole="button"
    accessibilityLabel={label}
    accessibilityHint={hint}
    accessibilityState={{selected: false}}
    onAccessibilityEscape={() => console.log('Escape pressed')}
    // Aesthetic-Usability: Still looks good
    style={styles.button}>
    {children}
  </Pressable>
);

// Accessible form input
const AccessibleInput = ({label, value, onChange, error}) => (
  <View>
    <Text nativeID="label">{label}</Text>
    <TextInput
      value={value}
      onChangeText={onChange}
      accessibilityLabel={label}
      accessibilityLabelledBy="label"
      accessibilityState={{invalid: !!error}}
      accessibilityValue={{text: value}}
    />
    {error && (
      <Text
        accessibilityRole="alert"
        accessibilityLiveRegion="assertive">
        {error}
      </Text>
    )}
  </View>
);

// Focus management for modals
const FocusTrapModal = ({visible, children}) => {
  const trapRef = useRef(null);

  useEffect(() => {
    if (visible) {
      // Trap focus within modal
      AccessibilityInfo.setAccessibilityFocus(trapRef.current);
    }
  }, [visible]);

  return (
    <Modal visible={visible}>
      <View ref={trapRef} accessible>
        {children}
      </View>
    </Modal>
  );
};
```

---

## STATE MANAGEMENT

### Loading States (Zeigarnik Effect)

```javascript
import {View, ActivityIndicator, Text} from 'react-native';

const LoadingState = ({message, progress}) => (
  <View style={styles.loadingContainer}>
    <ActivityIndicator size="large" color="#2196f3" />

    {/* Zeigarnik: Show incomplete state */}
    <Text style={styles.loadingMessage}>{message}</Text>

    {progress !== undefined && (
      <Text style={styles.progressText}>
        {Math.round(progress * 100)}% complete
      </Text>
    )}

    <Text style={styles.hint}>
      Please wait... (Peak-End: End positively)
    </Text>
  </View>
);

// Skeleton screens (Doherty Threshold)
const SkeletonCard = () => (
  <View style={styles.card}>
    <View style={styles.skeletonImage} />
    <View style={styles.skeletonTitle} />
    <View style={styles.skeletonText} />
    <View style={styles.skeletonText} />
  </View>
);
```

---

## MOBILE-SPECIFIC CONSIDERATIONS

### Safe Area Handling

```javascript
import {useSafeAreaInsets} from 'react-native-safe-area-context';

const SafeScreen = ({children}) => {
  const insets = useSafeAreaInsets();

  return (
    <View
      style={[
        styles.container,
        {
          paddingTop: insets.top,
          paddingBottom: insets.bottom,
          paddingLeft: insets.left,
          paddingRight: insets.right,
        },
      ]}>
      {children}
    </View>
  );
};
```

### Keyboard Handling

```javascript
import {KeyboardAvoidingView, Platform} from 'react-native';

const KeyboardAwareForm = ({children}) => (
  <KeyboardAvoidingView
    behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
    style={styles.container}
    keyboardVerticalOffset={Platform.select({
      ios: 100,
      android: 0,
    })}>
    {children}
  </KeyboardAvoidingView>
);
```

### Pull to Refresh (Doherty Threshold)

```javascript
import {RefreshControl, ScrollView} from 'react-native';

const RefreshableList = ({onRefresh, refreshing, children}) => (
  <ScrollView
    refreshControl={
      <RefreshControl
        refreshing={refreshing}
        onRefresh={onRefresh}
        tintColor="#2196f3"
        colors={['#2196f3']} // Android
        progressViewOffset={-10}
      />
    }>
    {children}
  </ScrollView>
);
```

---

## IMPLEMENTATION CHECKLIST

### Visual Design (Rules 4, 5, 22)
- [ ] Consistent colors using color palette
- [ ] Touch targets 44×44px minimum
- [ ] Visual hierarchy with size and color
- [ ] Shadows for depth (iOS: shadow, Android: elevation)

### Navigation (Rules 2, 3, 6, 21)
- [ ] Platform-specific patterns (iOS/Android)
- [ ] Bottom tabs: 3-5 items maximum
- [ ] Back button on left (platform convention)
- [ ] Clear active state indication

### Forms (Rules 7, 12, 18)
- [ ] Input height 48px for touch
- [ ] Labels positioned above inputs
- [ ] Error messages with solutions
- [ ] Progress indicators for multi-step forms

### Performance (Rule 9)
- [ ] List initial render < 400ms
- [ ] Smooth scrolling (60fps)
- [ ] Loading states for async operations
- [ ] Image optimization

### Accessibility (Rule 16)
- [ ] Accessibility labels on interactive elements
- [ ] Screen reader support
- [ ] Sufficient color contrast
- [ ] Focus management

### Platform Conventions (Rule 2)
- [ ] iOS: Large titles, centered
- [ ] Android: Toolbars with elevation
- [ ] Platform-specific animations
- [ ] Native-style controls

---

## QUICK REFERENCE: UX LAW APPLICATION IN REACT NATIVE

| Law | React Native Implementation |
|-----|---------------------------|
| **Fitt's Law** | Touch targets 44×44px, large buttons, grouped actions |
| **Jakob's Law** | Platform-specific navigation, native-style controls |
| **Hick's Law** | Limit tab items to 5, use filters, progressive disclosure |
| **Law of Similarity** | Consistent styling, color palette, reusable components |
| **Von Restorff Effect** | Active tab highlighting, primary button prominence |
| **Miller's Law** | List pagination, 5-7 menu items, chunked content |
| **Tesler's Law** | Auto-format inputs, smart defaults, keyboard types |
| **Law of Proximity** | Card grouping, form label spacing, button clusters |
| **Doherty Threshold** | Loading spinners, FastImage, list optimization |
| **Parkinson's Law** | MVP features, simple components, iterative design |
| **Postel's Law** | Flexible input validation, error recovery |
| **Cognitive Load** | Progressive disclosure, clear hierarchy |
| **Goal Gradient** | Progress bars, step indicators, loading percentages |
| **Peak-End Rule** | Positive completion screens, celebration animations |
| **Zeigarnik Effect** | Saved drafts, cart badges, task lists |
| **Design for Extremes** | Accessibility features, tooltips, keyboard support |
| **Occam's Razor** | Simple navigation, minimal dependencies |
| **KISS** | Clear component names, straightforward flows |
| **Hofstadter's Law** | Realistic timelines, MVP approach |
| **Yerkes-Dodson Law** | Progressive difficulty, tutorial levels |
| **Serial Position** | Important info first and last |
| **Aesthetic-Usability** | Smooth animations, polished UI, shadows |
| **Parkinson's Triviality** | Focus on core functionality over details |

---

## COMPONENT BEST PRACTICES

### 1. All Interactive Components
- Minimum 44×44px touch target (Fitt's Law)
- Immediate visual feedback < 100ms (Doherty Threshold)
- Accessibility labels (Design for Extremes)

### 2. List Components
- Use FlatList for large datasets (Performance)
- Implement initialNumToRender for fast load (Doherty Threshold)
- Add ListEmptyComponent (KISS - clear feedback)
- Pull to refresh (Jakob's Law - familiar pattern)

### 3. Form Components
- 48px height inputs (Fitt's Law)
- Labels above inputs (Law of Proximity)
- Inline validation (Postel's Law)
- Progress indicators (Goal Gradient)

### 4. Navigation Components
- Platform-specific patterns (Jakob's Law)
- Maximum 5 tabs (Hick's Law)
- Active state indication (Von Restorff Effect)
- Clear back button (Serial Position)

### 5. Modal Components
- Semi-transparent overlay (Aesthetic-Usability)
- Clear actions (Peak-End Rule)
- Focus trap (Accessibility)
- Dismiss on backdrop tap (Familiarity)

---

**Document Version**: 1.0
**Last Updated**: 2025-12-30
**For**: AI-Assisted React Native Development
**Platform**: iOS 12.4+, Android 5.0+
