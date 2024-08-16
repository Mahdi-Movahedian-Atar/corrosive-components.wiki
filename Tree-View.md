# Tree View
![image](https://github.com/user-attachments/assets/797b0018-a066-4412-96d3-494e4d55a570)
## Example:
```
export const App = component$(() => {
  const nodes = useStore([
    {
      id: 1,
      label: 'Parent 1',
      expanded: true,
      children: [
        { id: 2, label: 'Child 1.1' },
        { id: 3, label: 'Child 1.2' },
      ],
    },
    {
      id: 4,
      label: 'Parent 2',
      children: [
        { id: 5, label: 'Child 2.1' },
        {
          id: 6,
          label: 'Child 2.2',
          expanded: true,
          children: [
            { id: 7, label: 'Sub Child 2.2.1' },
            { id: 8, label: 'Sub Child 2.2.2' },
          ],
        },
      ],
    },
  ]);

  const handleSelect = $((id) => {
    console.log('Selected Node ID:', id);
  });

  return (
    <div>
      <h1>TreeView Example</h1>
      <TreeView
        nodes={nodes}
        onSelect={handleSelect}
        class="custom-treeview"
        style={{ border: '1px solid #ccc', padding: '10px' }}
      />
    </div>
  );
});
```
## TreeNode

| Property                | Type                 | Description                                                                                           |
|-------------------------|----------------------|-------------------------------------------------------------------------------------------------------|
| `id`                    | `any`                 | Unique identifier for the tree node.                                                                  |
| `label`                 | `string`              | The text label displayed for the tree node.                                                           |
| `expanded`              | `boolean`             | Determines whether the node's children are expanded (visible). Default is `false`.                   |
| `children`              | `TreeNode[]`          | An array of child nodes, allowing for hierarchical nesting.                                           |
| `isToggleDisabled`      | `boolean`             | Disables the ability to expand/collapse the node if set to `true`. Default is `false`.                |

## Props

| Prop                    | Type                                                     | Description                                                                                           |
|-------------------------|----------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| `nodes`                 | `TreeNode[]`                                              | The array of tree nodes to be displayed.                                                             |
| `disableAll`            | `boolean`                                                | Disables interaction with all nodes when set to `true`. Default is `false`.                          |
| `toggleComponent`       | `Component{ node: TreeNode; isExpanded: boolean }`       | Component used to render the toggle icon. Default is a simple arrow icon component.                   |
| `contentComponent`      | `Component{ node: TreeNode; isExpanded: boolean }`       | Component used to render the content of each node. Default is a simple text component displaying the node's label. |
| `class`                 | `string`                                                  | Custom CSS classes applied to the tree view container. Default is `undefined`.                       |
| `style`                 | `CSSProperties`                                          | Inline styles applied to the tree view container. Default is `undefined`.                           |
| `onSelect`              | `QRL<(id: any) => undefined>`                             | Callback function triggered when a node is selected. Default is `undefined`.                         |

## Source Code:
### Component:
```
export interface TreeNode {
  id: any
  label: string
  expanded?: boolean
  children?: TreeNode[]
  isToggleDisabled?: boolean
}

export interface TreeViewProps {
  nodes: TreeNode[]
  disableAll?: boolean
  toggleComponent?: Component<{ node: TreeNode; isExpanded: boolean }>
  contentComponent?: Component<{ node: TreeNode; isExpanded: boolean }>
  class?: string
  style?: CSSProperties
  onSelect?: QRL<(id: any) => undefined>
}

const TComponent = $((props: { node: TreeNode; isExpanded: boolean }) => {
  return (
    <i
      style={{ marginRight: '.5rem' }}
      class={`${props.isExpanded ? 'cc-shortArrow-down' : 'cc-shortArrow-left'} cc-icon-small`}
    />
  )
})
const CComponent = $((props: { node: TreeNode; isExpanded: boolean }) => {
  return <div>{props.node.label}</div>
})

const TreeNodeComponent = component$<{
  node: TreeNode
  ToggleComponent: any
  ContentComponent: any
  isDisabled: boolean
  onSelect?: QRL<(id: any) => undefined>
}>(
  ({
    node,
    ToggleComponent = undefined,
    ContentComponent = undefined,
    isDisabled = false,
    onSelect,
  }) => {
    const isExpanded = useSignal(node.expanded)

    const handleToggle = $(() => {
      if (!node.isToggleDisabled && !isDisabled) {
        isExpanded.value = !isExpanded.value
      }
    })

    return (
      <div>
        <div class={'cc-treeNode'}>
          <div
            onClick$={handleToggle}
            class={'cc-treeNode-toggle'}
            style={{
              cursor:
                node.isToggleDisabled || isDisabled ? `not-allowed` : `pointer`,
            }}
          >
            <ToggleComponent
              node={node}
              isExpanded={isExpanded.value ? isExpanded.value : false}
            />
          </div>
          <button
            onclick$={$(() => {
              onSelect && onSelect(node.id)
            })}
            class={'cc-treeNode-content'}
          >
            <ContentComponent
              node={node}
              isExpanded={isExpanded.value ? isExpanded.value : false}
            />
          </button>
        </div>
        {isExpanded.value && node.children && (
          <div style={{ marginLeft: 20 }}>
            {node.children.map((childNode) => (
              <TreeNodeComponent
                key={childNode.id}
                node={childNode}
                ToggleComponent={ToggleComponent}
                ContentComponent={ContentComponent}
                isDisabled={isDisabled}
                onSelect={onSelect}
              />
            ))}
          </div>
        )}
      </div>
    )
  }
)

export const TreeView = component$<TreeViewProps>(
  ({
    nodes,
    toggleComponent = TComponent,
    contentComponent = CComponent,
    disableAll = false,
    class: className = undefined,
    style = undefined,
    onSelect,
  }) => {
    return (
      <div class={className} style={style}>
        {nodes.map((node) => (
          <TreeNodeComponent
            key={node.id}
            node={node}
            ToggleComponent={toggleComponent}
            ContentComponent={contentComponent}
            isDisabled={disableAll}
            onSelect={onSelect}
          />
        ))}
      </div>
    )
  }
);
```
### Styles:
```
.cc-treeNode {
  display: flex;
  flex-direction: row;
  position: relative;
}

.cc-treeNode:hover {
  background: var(--accent-0);
}

.cc-treeNode-toggle {
  cursor: pointer;
}

.cc-treeNode-content {
  cursor: pointer;
}
```