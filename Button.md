# Button
![image](https://github.com/user-attachments/assets/8b180f90-b4fc-4318-9821-436c5134e63b)
## Example:
```
export const App = component$(() => {
  const handleClick = $(() => {
    alert("Button clicked!");
  });

  return (
    <div>
      <Button
        class="my-custom-class"
        style={{ margin: "10px" }}
        variant="outlined"
        color="success"
        rounded
        onClick={handleClick}
        raised
      >
        <span>Click Me</span>
      </Button>
    </div>
  );
});
```
| Property   | Type                                 | Description                                                 |
|------------|--------------------------------------|-------------------------------------------------------------|
| `class`    | `string`                             | Custom class names to apply to the button container.         |
| `disabled` | `boolean`                            | If `true`, disables the button.                              |
| `style`    | `CSSProperties`                      | Inline styles to apply to the button container.              |
| `variant`  | `"solid" \| "outlined" \| "text"`    | Defines the button style variant. Defaults to `"solid"`.     |
| `color`    | `"success" \| "error" \| "warning" \| "accent" \| "primary"` | Defines the button color. Defaults to `"primary"`. |
| `rounded`  | `boolean`                            | If `true`, applies rounded corners to the button.            |
| `onClick`  | `QRL<() => any>`                     | The click event handler.                                     |
| `raised`   | `boolean`                            | If `true`, applies a raised style to the button.             |

## Source Code:
### Component:
```
export interface ButtonProps {
  class?: string;
  disabled?: boolean;
  style?: CSSProperties;
  variant?: "solid" | "outlined" | "text";
  color?: "success" | "error" | "warning" | "accent" | "primary";
  rounded?: boolean;
  onClick?: QRL<() => any>;
  raised?: boolean;
}
export const Button = component$<ButtonProps>(
  ({
    disabled,
    class: className,
    style,
    variant = "solid",
    color = "primary",
    rounded = false,
    onClick,
    raised,
  }) => {
    return (
      <div class={className} style={style}>
        <button
          style={{ height: "100%", width: "100%" }}
          class={`cc-button-${variant} cc-button-${disabled ? "disabled" : color} ${rounded ? "cc-button-rounded" : "cc-button"} ${raised && "cc-button-raised"}`}
          disabled={disabled}
          onClick$={onClick}
        >
          <Slot />
        </button>
      </div>
    );
  },
);
```
### Styles:
```
.cc-button {
  border-radius: var(--corner);
  cursor: pointer;
  position: relative;
}

.cc-button-rounded {
  border-radius: 100vmax;
  cursor: pointer;
}

.cc-button-raised {
  box-shadow: 0 var(--width) var(--width) var(--secondary-2);
}

.cc-button-primary {
  background: var(--primary-0);
  border: var(--primary-0);
  color: var(--primary-0);
}

.cc-button-primary:hover {
  background: var(--primary-2);
  border: var(--primary-2);
  color: var(--primary-2);
}

.cc-button-primary:active {
  background: var(--tertiary-2);
  border: var(--tertiary-2);
  color: var(--tertiary-2);
}

.cc-button-success {
  background: var(--success-0);
  border: var(--success-0);
  color: var(--success-0);
}

.cc-button-success:hover {
  background: var(--success-1);
  border: var(--success-1);
  color: var(--success-1);
}

.cc-button-success:active {
  background: var(--success-2);
  border: var(--success-2);
  color: var(--success-2);
}

.cc-button-error {
  background: var(--error-0);
  border: var(--error-0);
  color: var(--error-0);
}

.cc-button-error:hover {
  background: var(--error-1);
  border: var(--error-1);
  color: var(--error-1);
}

.cc-button-error:active {
  background: var(--error-2);
  border: var(--error-2);
  color: var(--error-2);
}

.cc-button-warning {
  background: var(--warning-0);
  border: var(--warning-0);
  color: var(--warning-0);
}

.cc-button-warning:hover {
  background: var(--warning-1);
  border: var(--warning-1);
  color: var(--warning-1);
}

.cc-button-warning:active {
  background: var(--warning-2);
  border: var(--warning-2);
  color: var(--warning-2);
}

.cc-button-accent {
  background: var(--accent-0);
  border: var(--accent-0);
  color: var(--accent-0);
}

.cc-button-accent:hover {
  background: var(--accent-1);
  border: var(--accent-1);
  color: var(--accent-1);
}

.cc-button-accent:active {
  background: var(--accent-2);
  border: var(--accent-2);
  color: var(--accent-2);
}

.cc-button-disabled {
  background: var(--tertiary-0);
  border: var(--tertiary-0);
  color: var(--tertiary-0);
  cursor: auto;
}

.cc-button-solid,
.cc-button-solid:hover,
.cc-button-solid:active {
  border-style: solid;
  border-width: var(--width);
  color: var(--secondary-0);
}

.cc-button-text,
.cc-button-text:hover,
.cc-button-text:active {
  border: unset;
  background: unset;
}

.cc-button-outlined,
.cc-button-outlined:hover,
.cc-button-outlined:active {
  border-style: solid;
  border-width: var(--width);
  background: unset;
}
```