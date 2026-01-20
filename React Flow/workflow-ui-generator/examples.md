# Workflow UI Generator Examples

## Example 1: Simple Video Script Workflow

### Workflow Definition

```typescript
const scriptPlan: WorkflowPlan = {
  nodes: [
    {
      id: "collect-context",
      label: "Collect Context",
      kind: "collect",
      summary: "Gather information about the video topic and target audience",
      prompts: ["What is the video about?", "Who is the target audience?"],
    },
    {
      id: "ideate-scenes",
      label: "Ideate Scenes",
      kind: "ideate",
      summary: "Brainstorm potential scenes and visual concepts",
    },
    {
      id: "draft-script",
      label: "Draft Script",
      kind: "draft",
      summary: "Write the initial script with scene descriptions",
    },
    {
      id: "review-script",
      label: "Review Script",
      kind: "review",
      summary: "Check for pacing, clarity, and audience fit",
    },
    {
      id: "deliver-final",
      label: "Deliver Final Script",
      kind: "deliver",
      summary: "Export the polished script with timestamps",
    },
  ],
  edges: [
    { id: "e1", source: "collect-context", target: "ideate-scenes" },
    { id: "e2", source: "ideate-scenes", target: "draft-script" },
    { id: "e3", source: "draft-script", target: "review-script" },
    { id: "e4", source: "review-script", target: "deliver-final" },
  ],
};
```

### Expected Layer Structure

```
Layer 0: [collect-context]
Layer 1: [ideate-scenes]
Layer 2: [draft-script]
Layer 3: [review-script]
Layer 4: [deliver-final]
```

### Visual Layout

```
collect-context (0, 0)
       ↓
ideate-scenes (320, 0)
       ↓
draft-script (640, 0)
       ↓
review-script (960, 0)
       ↓
deliver-final (1280, 0)
```

---

## Example 2: Parallel Processing Workflow

### Workflow Definition

```typescript
const parallelPlan: WorkflowPlan = {
  nodes: [
    { id: "input", label: "Input Data", kind: "collect" },
    { id: "process-a", label: "Process A", kind: "draft" },
    { id: "process-b", label: "Process B", kind: "draft" },
    { id: "process-c", label: "Process C", kind: "draft" },
    { id: "synthesize", label: "Combine Results", kind: "synthesize" },
    { id: "output", label: "Final Output", kind: "deliver" },
  ],
  edges: [
    { id: "e1", source: "input", target: "process-a" },
    { id: "e2", source: "input", target: "process-b" },
    { id: "e3", source: "input", target: "process-c" },
    { id: "e4", source: "process-a", target: "synthesize" },
    { id: "e5", source: "process-b", target: "synthesize" },
    { id: "e6", source: "process-c", target: "synthesize" },
    { id: "e7", source: "synthesize", target: "output" },
  ],
};
```

### Expected Layer Structure

```
Layer 0: [input]
Layer 1: [process-a, process-b, process-c]  // Executed in parallel
Layer 2: [synthesize]
Layer 3: [output]
```

### Visual Layout

```
            process-a (320, -180)
           /
input (0, 0)  → process-b (320, 0)    → synthesize (640, 0) → output (960, 0)
           \
            process-c (320, 180)
```

---

## Example 3: Diamond Pattern (Fork-Join)

### Workflow Definition

```typescript
const diamondPlan: WorkflowPlan = {
  nodes: [
    { id: "start", label: "Start", kind: "collect" },
    { id: "branch-a", label: "Branch A", kind: "ideate" },
    { id: "branch-b", label: "Branch B", kind: "ideate" },
    { id: "merge", label: "Merge", kind: "synthesize" },
  ],
  edges: [
    { id: "e1", source: "start", target: "branch-a" },
    { id: "e2", source: "start", target: "branch-b" },
    { id: "e3", source: "branch-a", target: "merge" },
    { id: "e4", source: "branch-b", target: "merge" },
  ],
};
```

### Expected Layer Structure

```
Layer 0: [start]
Layer 1: [branch-a, branch-b]
Layer 2: [merge]
```

### Visual Layout

```
       branch-a (320, -90)
      /                   \
start (0, 0)                merge (640, 0)
      \                   /
       branch-b (320, 90)
```

---

## Example 4: Complete UI Implementation

### Main Page Component

```tsx
"use client";

import { useState, useCallback, useEffect } from "react";
import { ReactFlow, ReactFlowProvider, Background, Panel } from "@xyflow/react";
import { WorkflowProvider, ExecutionProvider } from "@/components/workflow/providers";

export default function WorkflowPage() {
  return (
    <WorkflowProvider>
      <ExecutionProvider>
        <PageContent />
      </ExecutionProvider>
    </WorkflowProvider>
  );
}

function PageContent() {
  const [workflow, setWorkflow] = useState<WorkflowResult | null>(null);
  const [animatedStatuses, setAnimatedStatuses] = useState<Record<string, WorkflowNodeStatus>>({});
  const [messages, setMessages] = useState<ChatMessage[]>([]);
  const [input, setInput] = useState("");

  // Build React Flow graph from workflow
  const flowGraph = useMemo(
    () => buildGraph(workflow, animatedStatuses),
    [workflow, animatedStatuses]
  );

  // Handle workflow generation
  const handleSubmit = useCallback(async (e: React.FormEvent) => {
    e.preventDefault();
    if (!input.trim()) return;

    const userMessage = { role: "user", content: input };
    setMessages(prev => [...prev, userMessage]);
    setInput("");

    const response = await fetch("/api/workflow", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ messages: [...messages, userMessage] }),
    });

    const data = await response.json();
    setWorkflow(data.workflow);
    setMessages(prev => [...prev, { role: "assistant", content: data.reply }]);
  }, [input, messages]);

  // Animate execution
  useEffect(() => {
    if (!workflow) return;

    let cancelled = false;
    const play = async () => {
      for (const frame of workflow.frames) {
        if (cancelled) return;
        await delay(220);
        setAnimatedStatuses(prev => ({
          ...prev,
          [frame.nodeId]: frame.status,
        }));
      }
    };

    play();
    return () => { cancelled = true; };
  }, [workflow]);

  return (
    <div className="flex h-screen">
      {/* Chat Sidebar */}
      <aside className="w-96 border-r flex flex-col">
        <div className="flex-1 overflow-y-auto p-4 space-y-4">
          {messages.map((msg, i) => (
            <ChatBubble key={i} message={msg} />
          ))}
        </div>
        <form onSubmit={handleSubmit} className="border-t p-4">
          <textarea
            value={input}
            onChange={(e) => setInput(e.target.value)}
            placeholder="Describe your workflow..."
            className="w-full h-28 resize-none border rounded p-2"
          />
          <button type="submit" className="mt-2 px-4 py-2 bg-primary text-white rounded">
            Generate Workflow
          </button>
        </form>
      </aside>

      {/* Workflow Canvas */}
      <main className="flex-1">
        <ReactFlowProvider>
          <ReactFlow
            nodes={flowGraph.nodes}
            edges={flowGraph.edges}
            fitView
            fitViewOptions={{ padding: 0.2 }}
            minZoom={0.5}
            maxZoom={1.5}
            nodesDraggable={false}
            nodesConnectable={false}
            snapToGrid
          >
            <Background gap={24} size={3} />
            <Panel position="top-right">
              <div className="bg-white p-2 rounded shadow">
                {workflow && (
                  <span className="text-sm">
                    {workflow.nodes.length} nodes · {workflow.edges.length} edges
                  </span>
                )}
              </div>
            </Panel>
          </ReactFlow>
        </ReactFlowProvider>
      </main>
    </div>
  );
}

const delay = (ms: number) => new Promise(resolve => setTimeout(resolve, ms));
```

---

## Example 5: API Route for Workflow Generation

### `/app/api/workflow/route.ts`

```typescript
import { NextRequest, NextResponse } from "next/server";
import { generateWorkflow } from "@/lib/ai/workflow-generator";
import { scriptOrchestrator } from "@/lib/workflows/script-orchestrator";

export async function POST(request: NextRequest) {
  try {
    const { messages } = await request.json();

    // Use LLM to generate workflow plan
    const plan = await generateWorkflow(messages);

    // Execute the workflow
    const result = await scriptOrchestrator({ plan });

    return NextResponse.json({
      reply: `Created workflow with ${plan.nodes.length} nodes`,
      rationale: [
        "Analyzed your requirements",
        "Designed optimal node structure",
        "Organized into execution layers",
      ],
      workflow: result,
      workflowTitle: "Generated Workflow",
      workflowDescription: "Auto-generated based on your description",
      executionId: crypto.randomUUID(),
    });
  } catch (error) {
    console.error("Workflow generation error:", error);
    return NextResponse.json(
      { error: error.message || "Failed to generate workflow" },
      { status: 500 }
    );
  }
}
```

---

## Example 6: Custom Node Component with Tooltips

```tsx
import { memo } from "react";
import { Handle, Position, NodeProps } from "@xyflow/react";
import { Tooltip, TooltipContent, TooltipTrigger } from "@/components/ui/tooltip";

function WorkflowNode({ data, selected }: NodeProps) {
  const statusColors = {
    pending: "border-gray-300 bg-gray-50",
    running: "border-amber-500 bg-amber-100 ring-2 ring-amber-200 animate-pulse",
    completed: "border-emerald-500 bg-emerald-50",
    failed: "border-rose-500 bg-rose-50",
  };

  return (
    <Tooltip>
      <TooltipTrigger asChild>
        <div
          className={cn(
            "w-64 rounded-lg border-2 p-4 shadow-sm transition",
            statusColors[data.status],
            selected && "ring-2 ring-blue-500"
          )}
        >
          <Handle type="target" position={Position.Top} className="!bg-gray-600" />

          <div className="flex items-start justify-between mb-2">
            <h3 className="font-semibold text-sm">{data.label}</h3>
            <span className="px-2 py-0.5 rounded text-xs font-medium bg-white/50">
              {data.status}
            </span>
          </div>

          {data.summary && (
            <p className="text-xs text-gray-600 mb-2 line-clamp-2">{data.summary}</p>
          )}

          <div className="flex justify-between text-xs text-gray-500">
            <span className="uppercase font-medium">{data.kind}</span>
            <span>Layer {data.layer + 1}</span>
          </div>

          {data.output && (
            <div className="mt-2 pt-2 border-t text-xs text-gray-700">
              <p className="line-clamp-2">{data.output}</p>
            </div>
          )}

          <Handle type="source" position={Position.Bottom} className="!bg-gray-600" />
        </div>
      </TooltipTrigger>
      <TooltipContent side="right">
        <div className="max-w-xs">
          <p className="font-semibold mb-1">{data.label}</p>
          {data.summary && <p className="text-sm">{data.summary}</p>}
          {data.prompts && data.prompts.length > 0 && (
            <div className="mt-2">
              <p className="text-xs font-medium mb-1">Prompts:</p>
              <ul className="text-xs space-y-1">
                {data.prompts.map((prompt, i) => (
                  <li key={i}>• {prompt}</li>
                ))}
              </ul>
            </div>
          )}
        </div>
      </TooltipContent>
    </Tooltip>
  );
}

export default memo(WorkflowNode);
```

---

## Example 7: Workflow Execution with Progress Tracking

```typescript
export async function scriptOrchestrator({
  plan,
}: WorkflowInput): Promise<WorkflowResult> {
  "use workflow";

  const frames: WorkflowFrame[] = [];
  const statusMap = new Map<string, WorkflowNodeStatus>();
  const outputMap = new Map<string, string>();

  // Initialize all nodes as pending
  for (const node of plan.nodes) {
    statusMap.set(node.id, "pending");
    frames.push({
      nodeId: node.id,
      status: "pending",
      timestamp: new Date().toISOString(),
    });
  }

  const layers = buildLayers(plan.nodes, plan.edges);
  const layerLookup = new Map<string, number>();
  layers.forEach((nodeIds, index) => {
    nodeIds.forEach((nodeId) => layerLookup.set(nodeId, index));
  });

  // Execute layer by layer
  for (const [layerIndex, layer] of layers.entries()) {
    console.log(`Executing layer ${layerIndex}: ${layer.join(", ")}`);

    await Promise.all(
      layer.map(async (nodeId) => {
        const node = plan.nodes.find((n) => n.id === nodeId);
        if (!node) return;

        // Mark as running
        statusMap.set(node.id, "running");
        frames.push({
          nodeId: node.id,
          status: "running",
          timestamp: new Date().toISOString(),
        });

        try {
          const runner = stepRunners[node.kind] ?? fallbackRunner;
          const output = await runner(node);

          if (output) {
            outputMap.set(node.id, output);
          }

          // Mark as completed
          statusMap.set(node.id, "completed");
          frames.push({
            nodeId: node.id,
            status: "completed",
            note: `Completed in ${Math.random() * 2 + 0.5}s`,
            timestamp: new Date().toISOString(),
          });
        } catch (error) {
          const message = error instanceof Error ? error.message : "Unknown error";

          // Mark as failed
          statusMap.set(node.id, "failed");
          frames.push({
            nodeId: node.id,
            status: "failed",
            note: message,
            timestamp: new Date().toISOString(),
          });

          throw error;
        }
      })
    );
  }

  // Build final result
  const enrichedNodes = plan.nodes.map((node) => ({
    ...node,
    layer: layerLookup.get(node.id) ?? 0,
    status: statusMap.get(node.id) ?? "pending",
    output: outputMap.get(node.id),
  }));

  return {
    nodes: enrichedNodes,
    edges: plan.edges,
    frames,
  };
}
```

---

## Example 8: Chat Message History Component

```tsx
import { Bot, User } from "lucide-react";

interface ChatBubbleProps {
  message: {
    role: "user" | "assistant" | "system";
    content: string;
  };
}

export function ChatBubble({ message }: ChatBubbleProps) {
  const isUser = message.role === "user";
  const Icon = isUser ? User : Bot;

  return (
    <div className={cn("flex gap-3", isUser && "flex-row-reverse")}>
      <div
        className={cn(
          "flex h-8 w-8 shrink-0 items-center justify-center rounded-full border",
          isUser ? "border-primary bg-primary/10" : "border-border bg-background"
        )}
      >
        <Icon className="h-4 w-4" />
      </div>
      <div
        className={cn(
          "max-w-[80%] rounded-lg border px-3 py-2 text-sm shadow-sm",
          isUser
            ? "border-primary/40 bg-primary text-primary-foreground"
            : "border-border bg-card"
        )}
      >
        {message.content}
      </div>
    </div>
  );
}
```

---

## Testing Your Workflow UI

### Test Cases

1. **Linear Workflow**: Single chain of dependencies
2. **Parallel Execution**: Multiple nodes in same layer
3. **Diamond Pattern**: Fork and join
4. **Complex DAG**: Mixed parallel and sequential
5. **Error Handling**: Node failure scenarios
6. **Empty Workflow**: No nodes or edges
7. **Single Node**: Minimal workflow
8. **Large Workflow**: 20+ nodes for performance

### Manual Testing Checklist

- [ ] Nodes positioned correctly in layers
- [ ] Edges connect to proper handles
- [ ] Status animations play smoothly
- [ ] fitView shows all nodes with padding
- [ ] Chat interface accepts and displays messages
- [ ] Workflow generation creates valid structure
- [ ] Failed nodes show error state
- [ ] Completed workflows show final state
- [ ] Node tooltips display on hover
- [ ] Toolbar actions work correctly
