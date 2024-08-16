# Badge
![image](https://github.com/user-attachments/assets/1a5fa986-1eac-476c-8a21-cd51dcea19d3)
## Example:
```
export const App = component$(() => {
  return (
    <Avatar fallback={'BG'}>
      <Badge
        class="custom-badge"
        size={12}
        sizeType="px"
        position="top-right"
        shape="circle"
        variant="solid"
        color="error"
      >
        +5
      </Badge>
    </Avatar>
  );
});
```
| Property   | Type                                         | Description                                                                 |
|------------|----------------------------------------------|-----------------------------------------------------------------------------|
| `class`    | `string`                                     | Additional custom class names to apply to the badge component.              |
| `style`    | `CSSProperties`                              | Inline styles to apply to the badge container. Defaults to `{ height: 0, width: 0 }`. |
| `size`     | `number`                                     | The size of the badge's font. Default is `15`.                              |
| `sizeType` | `'rem'` \| `'rm'` \| `'px'` \| `string`      | Specifies the unit for the badge size. Default is `'px'`.                   |
| `position` | `'top-right'` \| `'top-left'` \| `'bottom-right'` \| `'bottom-left'` | Position of the badge relative to its container. Default is `'top-right'`.  |
| `shape`    | `'circle'` \| `'square'` \| `number`         | The shape of the badge. Can be `'circle'`, `'square'`, or a numeric value representing a border radius percentage. Default is `'circle'`. |
| `variant`  | `'solid'` \| `'outlined'` \| `'text'`        | The visual style of the badge. Default is `'solid'`.                        |
| `color`    | `'success'` \| `'error'` \| `'warning'` \| `'accent'` \| `'primary'` | The color theme of the badge. Default is `'primary'`.                       |

## Source Code:
### Component:
```
export interface BadgeProps {
  class?: string
  style?: CSSProperties
  size?: number
  sizeType?: 'rem' | 'rm' | 'px' | string
  position?: 'top-right' | 'top-left' | 'bottom-right' | 'bottom-left'
  shape?: 'circle' | 'square' | number
  variant?: 'solid' | 'outlined' | 'text'
  color?: 'success' | 'error' | 'warning' | 'accent' | 'primary'
}

export const Badge = component$<BadgeProps>(
  ({
    class: className,
    style = {
      height: 0,
      width: 0,
    },
    size = 15,
    sizeType = 'px',
    shape = 'circle',
    position = 'top-right',
    variant = 'solid',
    color = 'primary',
  }) => {
    const thisStyles = {
      'font-size': size.toString() + sizeType,
      width: 'fit-content',
      height: 'fit-content',
      borderRadius:
        shape === 'circle'
          ? '50vmax'
          : shape === 'square'
            ? '0%'
            : shape.toString() + 'vmax',
    }

    return (
      <div class={className} style={style}>
        <span
          class={`cc-badge cc-badge-${position} cc-badge-${color} cc-badge-${variant}`}
          style={thisStyles}
        >
          <Slot />
        </span>
      </div>
    )
  }
)
```
### Styles:
```
.cc-badge {
  border: solid var(--width);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  position: absolute;
  text-align: center;
  font-weight: bold;
  padding: var(--width);
  margin: 0;
  box-sizing: border-box;
}

.cc-badge-top-right {
  top: 0;
  right: 0;
  transform: translate(50%, -50%);
}

.cc-badge-top-left {
  top: 0;
  left: 0;
  transform: translate(-50%, -50%);
}

.cc-badge-bottom-right {
  bottom: 0;
  right: 0;
  transform: translate(50%, 50%);
}

.cc-badge-bottom-left {
  bottom: 0;
  left: 0;
  transform: translate(-50%, 50%);
}

.cc-badge-primary {
  background: var(--primary-0);
  border-color: var(--primary-0);
  color: var(--primary-0);
}

.cc-badge-success {
  background: var(--success-0);
  border-color: var(--success-0);
  color: var(--success-0);
}

.cc-badge-error {
  background: var(--error-0);
  border-color: var(--error-0);
  color: var(--error-0);
}

.cc-badge-warning {
  background: var(--warning-0);
  border-color: var(--warning-0);
  color: var(--warning-0);
}

.cc-badge-accent {
  background: var(--accent-0);
  border-color: var(--accent-0);
  color: var(--accent-0);
}

.cc-badge-solid {
  color: var(--secondary-0);
}

.cc-badge-outlined {
  background: unset;
}

.cc-badge-text {
  background: unset;
  border: unset;
}
```