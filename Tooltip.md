# Tooltip
![image](https://github.com/user-attachments/assets/258cb8b0-4baa-4300-a640-e6b54b0c6a1a)
## Example:
```
export const App = component$(() => {
  return (
    <div>
      <Tooltip position="right" color="accent" variant="solid" delay={300}>
        <button>
          Hover me
          <div q:slot="content">This is a tooltip</div>
        </button>
      </Tooltip>
    </div>
  )
});
```
| Property    | Type                                                        | Description                                                                                           |
|-------------|-------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| `isActive`  | `boolean`                                                    | Controls whether the tooltip is always visible. Default is `false`.                                  |
| `disabled`  | `boolean`                                                    | Disables the tooltip when set to `true`. Default is `false`.                                          |
| `position`  | `'top' | 'right' | 'bottom' | 'left'`                     | Sets the position of the tooltip relative to the parent element. Default is `'top'`.                 |
| `delay`     | `number`                                                     | Delay in milliseconds before the tooltip appears or disappears. Default is `0`.                      |
| `class`     | `string`                                                     | Custom CSS classes applied to the tooltip container. Default is `undefined`.                         |
| `style`     | `CSSProperties`                                              | Inline styles applied to the tooltip container. Default is `{ position: 'relative', height: 'fit-content', width: 'fit-content' }`. |
| `color`     | `'success' | 'error' | 'warning' | 'accent' | 'primary'`     | Color theme for the tooltip. Default is `'primary'`.                                                 |
| `variant`   | `'solid' | 'outlined' | 'text'`                             | Visual variant of the tooltip. Default is `'outlined'`.                                              |


## Source Code:
### Component:
```
export interface TooltipProps {
  isActive?: boolean
  disabled?: boolean
  position?: 'top' | 'right' | 'bottom' | 'left'
  delay?: number
  class?: string
  style?: CSSProperties
  color?: 'success' | 'error' | 'warning' | 'accent' | 'primary'
  variant?: 'solid' | 'outlined' | 'text'
}

export function delayQrl<T>(fn: QRL<() => T>, delayInMs: number): Promise<T> {
  return new Promise((res) => {
    setTimeout(() => {
      res(fn())
    }, delayInMs)
  })
}

export const delay$ = implicit$FirstArg(delayQrl)

export const Tooltip = component$<TooltipProps>(
  ({
    isActive = false,
    disabled = false,
    position = 'top',
    delay = 0,
    class: className = undefined,
    style = {
      position: 'relative',
      height: 'fit-content',
      width: 'fit-content',
    },
    variant = 'outlined',
    color = 'primary',
  }) => {
    const visible = useSignal(false)

    const showTooltip = $(() => {
      !disabled &&
        delay$(() => {
          visible.value = true
        }, delay)
    })

    const hideTooltip = $(() => {
      !disabled &&
        delay$(() => {
          visible.value = false
        }, delay)
    })

    return (
      <span
        style={style}
        class={className}
        onMouseEnter$={showTooltip}
        onMouseLeave$={hideTooltip}
      >
        <Slot />
        {(isActive || visible.value) && (
          <div
            class={`cc-tooltip cc-tooltip-${position} cc-tooltip-${disabled ? 'disabled' : color} cc-tooltip-${variant}`}
          >
            <Slot name={'content'} />
          </div>
        )}
      </span>
    )
  }
);
```
### Styles:
```
.cc-tooltip {
  border: solid var(--width);
  border-radius: var(--corner);
  padding: var(--width);
  position: absolute;
  white-space: nowrap;
  z-index: 1000;
}

.cc-tooltip::after {
  content: '';
  position: absolute;
  border: 0.5rem solid transparent;
  border-radius: var(--corner);
}

.cc-tooltip-top {
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  margin-bottom: 10%;
}

.cc-tooltip-top::after {
  top: calc(100% - var(--width));
  left: 50%;
  border-top-color: inherit;
  transform: translateX(-50%);
}
.cc-tooltip-right {
  top: 50%;
  left: 100%;
  transform: translateY(-50%);
  margin-left: 20%;
}
.cc-tooltip-right::after {
  top: 50%;
  right: calc(100% - var(--width));
  border-right-color: inherit;
  transform: translateY(-50%);
}

.cc-tooltip-bottom {
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  margin-top: 10%;
}
.cc-tooltip-bottom::after {
  bottom: calc(100% - var(--width));
  left: 50%;
  border-bottom-color: inherit;
  transform: translateX(-50%);
}

.cc-tooltip-left {
  top: 50%;
  right: 100%;
  transform: translateY(-50%);
  margin-right: 10%;
}

.cc-tooltip-left::after {
  top: 50%;
  left: calc(100% - var(--width));
  border-left-color: inherit;
  transform: translateY(-50%);
}

.cc-tooltip-primary {
  background: var(--primary-0);
  border-color: var(--primary-0);
  color: var(--primary-0);
}

.cc-tooltip-success {
  background: var(--success-0);
  border-color: var(--success-0);
  color: var(--success-0);
}

.cc-tooltip-error {
  background: var(--error-0);
  border-color: var(--error-0);
  color: var(--error-0);
}

.cc-tooltip-warning {
  background: var(--warning-0);
  border-color: var(--warning-0);
  color: var(--warning-0);
}

.cc-tooltip-accent {
  background: var(--accent-0);
  border-color: var(--accent-0);
  color: var(--accent-0);
}

.cc-tooltip-disabled {
  background: var(--tertiary-0);
  border: var(--tertiary-0);
  color: var(--tertiary-0);
}

.cc-tooltip-solid {
  color: var(--secondary-0);
}

.cc-tooltip-outlined {
  background: unset;
}

.cc-tooltip-text {
  background: unset;
  border: unset;
}
```