# React Flow API Reference

## Core Components

### ReactFlow

Main component for rendering the flow canvas.

```tsx
<ReactFlow
  nodes={nodes}
  edges={edges}
  onNodesChange={onNodesChange}
  onEdgesChange={onEdgesChange}
  onConnect={onConnect}
  nodeTypes={nodeTypes}
  edgeTypes={edgeTypes}
  fitView
  fitViewOptions={{ padding: 0.2 }}
  minZoom={0.5}
  maxZoom={1.5}
  nodesDraggable={false}
  nodesConnectable={false}
  elementsSelectable={true}
  snapToGrid={true}
  proOptions={{ hideAttribution: true }}
>
  <Background />
  <Controls />
  <MiniMap />
  <Panel position="top-right">Custom UI</Panel>
</ReactFlow>
```

**Key Props:**
- `nodes`: Array of node objects
- `edges`: Array of edge objects
- `onNodesChange`: Handler for node changes (drag, select, etc.)
- `onEdgesChange`: Handler for edge changes
- `onConnect`: Handler when creating new connections
- `fitView`: Automatically fit all nodes in view on mount
- `fitViewOptions`: Options for fitView (padding, duration, etc.)
- `nodesDraggable`: Enable/disable node dragging
- `nodesConnectable`: Enable/disable connecting nodes
- `snapToGrid`: Snap nodes to grid when dragging

### ReactFlowProvider

Provides context for React Flow hooks. Required for `useReactFlow` and related hooks.

```tsx
<ReactFlowProvider>
  <ReactFlow nodes={nodes} edges={edges} />
</ReactFlowProvider>
```

### Background

Renders a background pattern (dots, lines, or cross).

```tsx
<Background
  gap={24}        // Grid spacing
  size={3}        // Dot/line size
  color="#ddd"    // Pattern color
  variant={BackgroundVariant.Dots}  // Dots, Lines, or Cross
/>
```

### Controls

UI controls for zoom and fit view.

```tsx
<Controls
  position="bottom-right"
  showInteractive={false}
  showZoom={true}
  showFitView={true}
/>
```

### MiniMap

Overview map of the entire flow.

```tsx
<MiniMap
  pannable={true}
  zoomable={true}
  nodeColor={(node) => {
    if (node.data.status === 'running') return '#f59e0b';
    if (node.data.status === 'completed') return '#10b981';
    return '#d1d5db';
  }}
/>
```

### Panel

Container for custom UI overlays.

```tsx
<Panel position="top-left">
  <button onClick={handleAction}>Action</button>
</Panel>
```

**Positions:** `top-left`, `top-center`, `top-right`, `bottom-left`, `bottom-center`, `bottom-right`

## Hooks

### useNodesState

Manages node state with built-in change handlers.

```tsx
const [nodes, setNodes, onNodesChange] = useNodesState(initialNodes);
```

### useEdgesState

Manages edge state with built-in change handlers.

```tsx
const [edges, setEdges, onEdgesChange] = useEdgesState(initialEdges);
```

### useReactFlow

Access the React Flow instance (requires `ReactFlowProvider`).

```tsx
const {
  getNodes,
  getEdges,
  setNodes,
  addNodes,
  deleteElements,
  fitView,
  zoomIn,
  zoomOut,
  setCenter,
  screenToFlowPosition,
} = useReactFlow();
```

**Common methods:**
- `getNodes()`: Get current nodes
- `getEdges()`: Get current edges
- `setNodes(nodes)`: Replace all nodes
- `addNodes(node | nodes)`: Add new node(s)
- `deleteElements({ nodes, edges })`: Delete specified elements
- `fitView(options)`: Fit all nodes in view
- `zoomIn()` / `zoomOut()`: Zoom controls
- `setCenter(x, y, options)`: Center view on coordinates
- `screenToFlowPosition({ x, y })`: Convert screen coords to flow coords

### useHandleConnections

Track connections to specific handles.

```tsx
const connections = useHandleConnections({
  type: 'source',  // or 'target'
  id: 'output-a',  // handle ID (optional)
});
```

### useNodesData

Get data from specified node IDs.

```tsx
const nodeIds = ['node-1', 'node-2'];
const nodesData = useNodesData(nodeIds);
```

## Node Types

### Node Object Structure

```typescript
interface Node<T = any> {
  id: string;
  position: { x: number; y: number };
  data: T;
  type?: string;
  selected?: boolean;
  draggable?: boolean;
  connectable?: boolean;
  selectable?: boolean;
  width?: number;
  height?: number;
  style?: React.CSSProperties;
  className?: string;
}
```

### Built-in Node Types

- `default`: Standard node
- `input`: Node with only source handles
- `output`: Node with only target handles

### Custom Node Component

```tsx
import { memo } from 'react';
import { Handle, Position, NodeProps } from '@xyflow/react';

function CustomNode({ data, selected }: NodeProps) {
  return (
    <div className={cn("custom-node", selected && "selected")}>
      <Handle type="target" position={Position.Top} />
      <div>{data.label}</div>
      <Handle type="source" position={Position.Bottom} />
    </div>
  );
}

export default memo(CustomNode);

// Register with ReactFlow
const nodeTypes = { custom: CustomNode };
<ReactFlow nodeTypes={nodeTypes} />
```

### Handle Component

Connection points on nodes.

```tsx
<Handle
  type="source"           // or "target"
  position={Position.Top} // Top, Bottom, Left, Right
  id="output-a"          // Unique ID for multiple handles
  isConnectable={true}
  onConnect={(connections) => console.log(connections)}
  onDisconnect={(connections) => console.log(connections)}
  style={{ background: '#555' }}
/>
```

## Edge Types

### Edge Object Structure

```typescript
interface Edge {
  id: string;
  source: string;      // Source node ID
  target: string;      // Target node ID
  sourceHandle?: string;
  targetHandle?: string;
  type?: string;
  animated?: boolean;
  label?: string | ReactNode;
  labelStyle?: React.CSSProperties;
  style?: React.CSSProperties;
  markerEnd?: EdgeMarker;
  data?: any;
}
```

### Built-in Edge Types

- `default`: Bezier curve
- `straight`: Straight line
- `step`: Step line with 90° angles
- `smoothstep`: Rounded step line (recommended)

### Custom Edge Component

```tsx
import { BaseEdge, EdgeProps, getBezierPath } from '@xyflow/react';

function CustomEdge({
  id,
  sourceX,
  sourceY,
  targetX,
  targetY,
  sourcePosition,
  targetPosition,
  style = {},
  markerEnd,
  data,
}: EdgeProps) {
  const [edgePath, labelX, labelY] = getBezierPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
  });

  return (
    <BaseEdge
      id={id}
      path={edgePath}
      markerEnd={markerEnd}
      style={{
        ...style,
        strokeWidth: 2,
        stroke: data?.color || '#b1b1b7',
      }}
    />
  );
}

// Register with ReactFlow
const edgeTypes = { custom: CustomEdge };
<ReactFlow edgeTypes={edgeTypes} />
```

## Utility Functions

### addEdge

Add a new edge to the edges array.

```tsx
import { addEdge } from '@xyflow/react';

const onConnect = useCallback(
  (connection) => setEdges((eds) => addEdge(connection, eds)),
  [setEdges]
);
```

### getBezierPath

Generate Bezier curve path for edges.

```tsx
import { getBezierPath } from '@xyflow/react';

const [path, labelX, labelY] = getBezierPath({
  sourceX: 100,
  sourceY: 50,
  sourcePosition: Position.Right,
  targetX: 300,
  targetY: 150,
  targetPosition: Position.Left,
  curvature: 0.25,
});
```

### getSmoothStepPath

Generate smooth step path for edges.

```tsx
import { getSmoothStepPath } from '@xyflow/react';

const [path, labelX, labelY] = getSmoothStepPath({
  sourceX: 100,
  sourceY: 50,
  sourcePosition: Position.Right,
  targetX: 300,
  targetY: 150,
  targetPosition: Position.Left,
  borderRadius: 10,
});
```

### getStraightPath

Generate straight line path for edges.

```tsx
import { getStraightPath } from '@xyflow/react';

const [path, labelX, labelY] = getStraightPath({
  sourceX: 100,
  sourceY: 50,
  targetX: 300,
  targetY: 150,
});
```

### getNodesBounds

Get bounding box for multiple nodes.

```tsx
import { getNodesBounds } from '@xyflow/react';

const bounds = getNodesBounds(nodes);
// Returns: { x: number, y: number, width: number, height: number }
```

### getIncomers / getOutgoers

Get connected nodes.

```tsx
import { getIncomers, getOutgoers } from '@xyflow/react';

const incomingNodes = getIncomers(node, nodes, edges);
const outgoingNodes = getOutgoers(node, nodes, edges);
```

### getConnectedEdges

Get all edges connected to specified nodes.

```tsx
import { getConnectedEdges } from '@xyflow/react';

const selectedNodes = nodes.filter(n => n.selected);
const connectedEdges = getConnectedEdges(selectedNodes, edges);
```

## Position Enum

```typescript
import { Position } from '@xyflow/react';

Position.Top
Position.Bottom
Position.Left
Position.Right
```

## Common Patterns

### Auto-layout by Layers

```typescript
const columnOffset = 320;
const rowOffset = 180;

const nodes = layers.flatMap((layer, layerIndex) => {
  const middle = (layer.length - 1) / 2;

  return layer.map((nodeId, index) => ({
    id: nodeId,
    position: {
      x: layerIndex * columnOffset,
      y: (index - middle) * rowOffset,
    },
    data: { /* ... */ },
  }));
});
```

### Animated Edge During Execution

```typescript
const edges = workflow.edges.map(edge => ({
  ...edge,
  animated: nodeStatuses[edge.source] === 'running',
  style: { strokeWidth: 2 },
}));
```

### Custom Node with Status Styling

```tsx
const statusStyles = {
  pending: "border-dashed bg-muted/30",
  running: "border-amber-500 bg-amber-100 animate-pulse",
  completed: "border-emerald-500 bg-emerald-50",
  failed: "border-rose-500 bg-rose-50",
};

<div className={cn("node", statusStyles[status])} />
```

## Performance Optimization

1. **Memoize custom components**: Use `memo()` for nodes and edges
2. **Use node IDs strategically**: Stable IDs prevent unnecessary re-renders
3. **Debounce position updates**: When dragging, debounce state updates
4. **Limit node complexity**: Keep custom node components simple
5. **Use `fitViewOptions.duration`**: Smooth animations (800ms recommended)

## TypeScript Types

```typescript
import type {
  Node,
  Edge,
  NodeProps,
  EdgeProps,
  Connection,
  OnNodesChange,
  OnEdgesChange,
  OnConnect,
} from '@xyflow/react';
```
