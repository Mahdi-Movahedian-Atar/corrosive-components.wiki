# Button Group
![image](https://github.com/user-attachments/assets/c6419ce7-3ed0-4b6b-aef0-54f931b542e6)
## Example:
```
const buttonMembers: ButtonMembers[] = [
  { id: 0, color: "success", disabled: false, onClick: $(() => alert("Button 1 clicked!")) },
  { id: 1, color: "error", disabled: false, onClick: $(() => alert("Button 2 clicked!")) },
  { id: 2, color: "warning", disabled: true, onClick: $(() => alert("Button 3 clicked!")) },
];

export const App = component$(() => {
  return (
    <ButtonGroup
      members={buttonMembers}
      class="my-button-group"
      style={{ margin: "10px" }}
      variant="outlined"
      color="primary"
      rounded
      raised
      vertical
    >
      <h1 q:slot={"0"}>Buttom</h1>
      <h1 q:slot={"1"}>Buttom</h1>
      <h1 q:slot={"2"}>Buttom</h1>
    </ButtonGroup>
  );
});
```
## ButtonMembers

| Property   | Type                                    | Description                           |
|------------|-----------------------------------------|---------------------------------------|
| `id`       | `number`                                | Unique identifier for the button.     |
| `disabled` | `boolean`                               | If true, disables the button.         |
| `color`    | `"success" \| "error" \| "warning" \| "accent" \| "primary"` | Defines the button color.             |
| `onClick`  | `QRL<() => void>`                       | The click event handler for the button.|

## Props

| Property   | Type                                    | Description                                                  |
|------------|-----------------------------------------|--------------------------------------------------------------|
| `members`  | `ButtonMembers[]`                       | List of button members in the group.                         |
| `class`    | `string`                                | Custom class names to apply to the button group container.   |
| `disabled` | `boolean`                               | If true, disables all buttons in the group.                  |
| `style`    | `CSSProperties`                         | Inline styles to apply to the button group container.        |
| `variant`  | `"solid" \| "outlined" \| "text"`       | Defines the button style variant. Defaults to `"solid"`.     |
| `color`    | `"success" \| "error" \| "warning" \| "accent" \| "primary"` | Defines the default button color. Defaults to `"primary"`. |
| `rounded`  | `boolean`                               | If true, applies rounded corners to the buttons.             |
| `raised`   | `boolean`                               | If true, applies a raised style to the buttons.              |
| `vertical` | `boolean`                               | If true, displays the buttons vertically instead of horizontally.|

## Source Code:
### Component:
```
export interface ButtonMembers {
  id: number;
  disabled?: boolean;
  color?: "success" | "error" | "warning" | "accent" | "primary";
  onClick?: QRL<() => void>;
}

export interface ButtonGroupProps {
  members: ButtonMembers[];
  class?: string;
  disabled?: boolean;
  style?: CSSProperties;
  variant?: "solid" | "outlined" | "text";
  color?: "success" | "error" | "warning" | "accent" | "primary";
  rounded?: boolean;
  raised?: boolean;
  vertical?: boolean;
}
export const ButtonGroup = component$<ButtonGroupProps>(
  ({
    members,
    disabled,
    class: className,
    style,
    variant = "solid",
    color = "primary",
    rounded = false,
    raised,
    vertical,
  }) => {
    return (
      <div
        class={`${vertical ? "cc-buttonGroup-vertical" : "cc-buttonGroup-horizontal"} ${raised && "cc-buttonGroup-raised"} ${rounded ? "cc-buttonGroup-rounded" : "cc-buttonGroup"} ${className}`}
        style={style}
      >
        {members.map((value) => {
          const d = disabled || value.disabled;

          return (
            <button
              class={`${vertical ? "cc-buttonGroup-vertical" : "cc-buttonGroup-horizontal"} cc-buttonGroup-content-${d ? "disabled" : value.color ? value.color : color} cc-buttonGroup-${variant}`}
              onClick$={value.onClick}
              disabled={d}
            >
              <Slot name={value.id.toString()} />
            </button>
          );
        })}
      </div>
    );
  },
);
```
### Styles:
```
.cc-buttonGroup,
.cc-buttonGroup-rounded {
  position: relative;
  cursor: pointer;
  overflow: hidden;
  display: inline-flex;
  flex-wrap: nowrap;
}

.cc-buttonGroup button,
.cc-buttonGroup-rounded button{
  width: 100%;
}

.cc-buttonGroup {
  border-radius: var(--corner);
}

.cc-buttonGroup-rounded {
  border-radius: 100vmax;
}

.cc-buttonGroup-raised {
  box-shadow: 0 var(--width) var(--width) var(--secondary-2);
}

.cc-buttonGroup-content-primary {
  background: var(--primary-0);
  border: var(--primary-0);
  color: var(--primary-0);
  cursor: pointer;
}

.cc-buttonGroup-content-primary:hover {
  background: var(--primary-2);
  border: var(--primary-2);
  color: var(--primary-2);
}

.cc-buttonGroup-content-primary:active {
  background: var(--tertiary-2);
  border: var(--tertiary-2);
  color: var(--tertiary-2);
}

.cc-buttonGroup-content-success {
  background: var(--success-0);
  border: var(--success-0);
  color: var(--success-0);
  cursor: pointer;
}

.cc-buttonGroup-content-success:hover {
  background: var(--success-1);
  border: var(--success-1);
  color: var(--success-1);
}

.cc-buttonGroup-content-success:active {
  background: var(--success-2);
  border: var(--success-2);
  color: var(--success-2);
}

.cc-buttonGroup-content-error {
  background: var(--error-0);
  border: var(--error-0);
  color: var(--error-0);
  cursor: pointer;
}

.cc-buttonGroup-content-error:hover {
  background: var(--error-1);
  border: var(--error-1);
  color: var(--error-1);
}

.cc-buttonGroup-content-error:active {
  background: var(--error-2);
  border: var(--error-2);
  color: var(--error-2);
}

.cc-buttonGroup-content-warning {
  background: var(--warning-0);
  border: var(--warning-0);
  color: var(--warning-0);
  cursor: pointer;
}

.cc-buttonGroup-content-warning:hover {
  background: var(--warning-1);
  border: var(--warning-1);
  color: var(--warning-1);
}

.cc-buttonGroup-content-warning:active {
  background: var(--warning-2);
  border: var(--warning-2);
  color: var(--warning-2);
}

.cc-buttonGroup-content-accent {
  background: var(--accent-0);
  border: var(--accent-0);
  color: var(--accent-0);
  cursor: pointer;
}

.cc-buttonGroup-content-accent:hover {
  background: var(--accent-1);
  border: var(--accent-1);
  color: var(--accent-1);
}

.cc-buttonGroup-content-accent:active {
  background: var(--accent-2);
  border: var(--accent-2);
  color: var(--accent-2);
}

.cc-buttonGroup-content-disabled {
  background: var(--tertiary-0);
  border: var(--tertiary-0);
  color: var(--tertiary-0);
  cursor: auto;
}

.cc-buttonGroup-vertical {
  flex-direction: column;
}

.cc-buttonGroup-outlined {
  border-width: var(--width);
}

.cc-buttonGroup-horizontal .cc-buttonGroup-solid,
.cc-buttonGroup-horizontal .cc-buttonGroup-solid:hover,
.cc-buttonGroup-horizontal .cc-buttonGroup-solid:active {
  color: var(--secondary-0);
  margin-left: var(--width);
  margin-right: var(--width);
}

.cc-buttonGroup-vertical .cc-buttonGroup-solid,
.cc-buttonGroup-vertical .cc-buttonGroup-solid:hover,
.cc-buttonGroup-vertical .cc-buttonGroup-solid:active {
  color: var(--secondary-0);
  margin-top: var(--width);
  margin-bottom: var(--width);
}

.cc-buttonGroup-horizontal button:first-child,
.cc-buttonGroup-horizontal button:first-child:hover,
.cc-buttonGroup-horizontal button:first-child:active {
  border-top-left-radius: var(--corner);
  border-bottom-left-radius: var(--corner);
  border-left-width: var(--width);
  margin-left: unset;
}
.cc-buttonGroup-vertical button:first-child,
.cc-buttonGroup-vertical button:first-child:hover,
.cc-buttonGroup-vertical button:first-child:active {
  border-top-left-radius: var(--corner);
  border-top-right-radius: var(--corner);
  border-top-width: var(--width);
  margin-top: unset;
}
.cc-buttonGroup-horizontal button:last-child,
.cc-buttonGroup-horizontal button:last-child:hover,
.cc-buttonGroup-horizontal button:last-child:active {
  border-top-right-radius: var(--corner);
  border-bottom-right-radius: var(--corner);
  border-right-width: var(--width);
  margin-right: unset;
}
.cc-buttonGroup-vertical button:last-child,
.cc-buttonGroup-vertical button:last-child:hover,
.cc-buttonGroup-vertical button:last-child:active {
  border-bottom-right-radius: var(--corner);
  border-bottom-left-radius: var(--corner);
  border-bottom-width: var(--width);
  margin-bottom: unset;
}

.cc-buttonGroup-rounded.cc-buttonGroup-horizontal button:first-child,
.cc-buttonGroup-rounded.cc-buttonGroup-horizontal button:first-child:hover,
.cc-buttonGroup-rounded.cc-buttonGroup-horizontal button:first-child:active {
  border-top-left-radius: 100vmax;
  border-bottom-left-radius: 100vmax;
}
.cc-buttonGroup-rounded.cc-buttonGroup-vertical button:first-child,
.cc-buttonGroup-rounded.cc-buttonGroup-vertical button:first-child:hover,
.cc-buttonGroup-rounded.cc-buttonGroup-vertical button:first-child:active {
  border-top-left-radius: 100vmax;
  border-top-right-radius: 100vmax;
}
.cc-buttonGroup-rounded.cc-buttonGroup-horizontal button:last-child,
.cc-buttonGroup-rounded.cc-buttonGroup-horizontal button:last-child:hover,
.cc-buttonGroup-rounded.cc-buttonGroup-horizontal button:last-child:active {
  border-top-right-radius: 100vmax;
  border-bottom-right-radius: 100vmax;
}
.cc-buttonGroup-rounded.cc-buttonGroup-vertical button:last-child,
.cc-buttonGroup-rounded.cc-buttonGroup-vertical button:last-child:hover,
.cc-buttonGroup-rounded.cc-buttonGroup-vertical button:last-child:active {
  border-bottom-right-radius: 100vmax;
  border-bottom-left-radius: 100vmax;
}

.cc-buttonGroup-horizontal .cc-buttonGroup-text:last-child,
.cc-buttonGroup-horizontal .cc-buttonGroup-text:last-child:hover,
.cc-buttonGroup-horizontal .cc-buttonGroup-text:last-child:active {
  border-right-width: 0px;
}
.cc-buttonGroup-horizontal .cc-buttonGroup-text:first-child,
.cc-buttonGroup-horizontal .cc-buttonGroup-text:first-child:hover,
.cc-buttonGroup-horizontal .cc-buttonGroup-text:first-child:active {
  border-left-width: 0px;
}
.cc-buttonGroup-vertical .cc-buttonGroup-text:last-child,
.cc-buttonGroup-vertical .cc-buttonGroup-text:last-child:hover,
.cc-buttonGroup-vertical .cc-buttonGroup-text:last-child:active {
  border-bottom-width: 0px;
}
.cc-buttonGroup-vertical .cc-buttonGroup-text:first-child,
.cc-buttonGroup-vertical .cc-buttonGroup-text:first-child:hover,
.cc-buttonGroup-vertical .cc-buttonGroup-text:first-child:active {
  border-top-width: 0px;
}

.cc-buttonGroup-text,
.cc-buttonGroup-text:hover,
.cc-buttonGroup-text:active {
  border-width: 0px;
  background: unset;
}

.cc-buttonGroup-outlined,
.cc-buttonGroup-outlined:hover,
.cc-buttonGroup-outlined:active {
  background: unset;
}

.cc-buttonGroup-horizontal button,
.cc-buttonGroup-horizontal button:hover,
.cc-buttonGroup-horizontal button:active {
  border-style: solid;
  border-right-width: calc(var(--width) * 0.5);
  border-left-width: calc(var(--width) * 0.5);
}

.cc-buttonGroup-vertical button,
.cc-buttonGroup-vertical button:hover,
.cc-buttonGroup-vertical button:active {
  border-style: solid;
  border-top-width: calc(var(--width) * 0.5);
  border-bottom-width: calc(var(--width) * 0.5);
}
```