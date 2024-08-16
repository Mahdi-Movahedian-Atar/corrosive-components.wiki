# Skeleton
![image](https://github.com/user-attachments/assets/42a5858b-2eac-409c-9d94-2668f3ed464e)
## Example:
```
export const App = component$(() => {
  return (
    <div style={{ display: 'flex', gap: '1rem' }}>
      <Skeleton />

      <Skeleton height="50px" width="200px" rounded />

      <Skeleton height="40px" width="100%" animation="pulse" color="error" />

      <Skeleton height="100px" width="300px" variant="outlined" />

      <Skeleton height="50px" width="50px" rounded={true} animation="wave" />
    </div>
  );
});
```
| Property   | Type                                             | Description                                                                                                     |
|------------|--------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| `height`   | `string`                                         | Specifies the height of the skeleton. Default is `'100%'`.                                                      |
| `width`    | `string`                                         | Specifies the width of the skeleton. Default is `'100%'`.                                                       |
| `animation`| `'wave' \| 'pulse' \| 'none'`                    | Type of animation applied to the skeleton: `'wave'`: A wave-like animation. `'pulse'`: A pulsing animation. `'none'`: No animation. Default is `'wave'`. |
| `color`    | `'success' \| 'error' \| 'warning' \| 'accent' \| 'primary'` | Color theme of the skeleton. Default is `'primary'`.                                                            |
| `variant`  | `'solid' \| 'outlined'`                          | Style variant of the skeleton: `'solid'`: Solid background. `'outlined'`: Outlined background. Default is `'solid'`. |
| `rounded`  | `boolean`                                        | If `true`, applies rounded corners to the skeleton. Default is `false`.                                         |
| `class`    | `string`                                         | Additional CSS classes for custom styling. Default is `undefined`.                                              |
| `style`    | `CSSProperties`                                  | Inline styles for the skeleton. Default is `{ display: 'inline-flex', height: '100%', width: '100%', alignContent: 'center' }`. |


## Source Code:
### Component:
```
export interface skeletonProps {
  height?: string
  width?: string
  animation?: 'wave' | 'pulse' | 'none'
  color?: 'success' | 'error' | 'warning' | 'accent' | 'primary'
  variant?: 'solid' | 'outlined'
  rounded?: boolean
  class?: string
  style?: CSSProperties
}

export const Skeleton = component$<skeletonProps>(
  ({
    height = '100%',
    width = '100%',
    animation = 'wave',
    color = 'primary',
    variant = 'solid',
    rounded = false,
    class: className = undefined,
    style = {
      display: 'inline-flex',
      height: '100%',
      width: '100%',
      alignContent: 'center',
    },
  }) => (
    <div style={style} class={className}>
      <div
        style={{ height, width }}
        class={`cc-skeleton ${rounded && 'cc-skeleton-rounded'} cc-skeleton-${animation} cc-skeleton-${color} cc-skeleton-${variant}`}
      />
    </div>
  )
)
```
### Styles:
```
@keyframes wave {
  0% {
    transform: translateX(-200%);
  }
  100% {
    transform: translateX(200%);
  }
}
@keyframes pulse {
  0% {
    opacity: 0%;
  }
  25% {
    opacity: 0%;
  }
  50% {
    opacity: 100%;
  }
  75% {
    opacity: 0%;
  }
  100% {
    opacity: 0%;
  }
}

.cc-skeleton {
  border-radius: var(--corner);
  overflow: hidden;
}
.cc-skeleton-rounded {
  border-radius: 100vh;
}

.cc-skeleton-primary {
  background: var(--primary-0);
  border-color: var(--primary-0);
  color: var(--primary-2);
}
.cc-skeleton-success {
  background: var(--success-0);
  border-color: var(--success-0);
  color: var(--success-1);
}
.cc-skeleton-error {
  background: var(--error-0);
  border-color: var(--error-0);
  color: var(--error-1);
}
.cc-skeleton-warning {
  background: var(--warning-0);
  border-color: var(--warning-0);
  color: var(--warning-1);
}
.cc-skeleton-accent {
  background: var(--accent-0);
  border-color: var(--accent-0);
  color: var(--accent-1);
}

.cc-skeleton-outlined {
  background: unset;
  border: solid var(--width);
}

.cc-skeleton-wave::after,
.cc-skeleton-pulse::after {
  display: inline-block;
  content: '';
  width: 200%;
  height: 100%;
}
.cc-skeleton-wave::after {
  animation: wave 2s ease-in-out infinite;
  background-image: linear-gradient(
    to right,
    transparent,
    currentColor,
    currentColor,
    transparent
  );
}
.cc-skeleton-pulse::after {
  animation: pulse 2s ease-in-out infinite;
  background: currentColor;
}
```