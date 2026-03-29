# React Migration Readiness MVP

A React 19 + Vite MVP for the same healthcare care-coordination workspace used in the Angular comparison.

## What this workspace is

The fictional product is **Boston Triage CareOps**.
It simulates a logged-in operator workspace used during a healthcare modernization effort, where a care-operations or release-desk user needs to:

- review a live queue of cases
- apply shared filters
- inspect the selected case
- refresh a fake endpoint
- observe how the activity log reacts across the same shared store

This repo is the **stabilized React variant** of that story.

## What changed in the UI and why

The current screen intentionally removed tutorial-style explanation from the main page.

Instead of narrating shared state inside the UI, the app now behaves like a leaner operations form:
- header first-glance information
- collapsible filters
- queue and selected case as the main work area
- bounded local scrolling for the queue and the activity log

That makes the workspace feel more like a real CRM/ERP-style screen while still exposing the same technical ideas through behavior.

## What the operator sees first

### 1. Ribbon header
The top ribbon includes:
- product identity: **Boston Triage CareOps**
- current date and time
- framework label: **React 19 stabilized MVP**
- action buttons such as **Refresh endpoint** and **Clear log from parent**
- summary counters in one row
- logged-in operator identity on the right

### 2. Filters panel
The filters area is collapsible so the queue remains visible and important.

When expanded, it demonstrates:
- shared status filtering
- text search
- urgent/high-attention toggle
- clear/reset actions
- refresh interaction through the same store
- parent-triggered focus via ref behavior

### 3. Patient workflow queue
This is the main reactive list area.

It uses a bounded visible height with local scroll so the screen behaves like an operational workspace, not a long document. The queue is where filter changes should become obvious immediately.

### 4. Selected care case
The detail panel shows the currently selected work item and updates from the same shared store.

### 5. Operator activity log
The activity log is bounded and scrollable as well. It serves as the clearest behavioral proof that multiple parts of the app are touching the same store.

## What migration readiness means here

Migration readiness is expressed through predictable behavior:
- filters, counters, queue selection, and detail panels react to one shared store
- a reviewer can explain what changed after each action
- the screen remains compact and believable enough to resemble a real operator-facing form
- the same business story can be compared against Angular without relying on different wording or a tutorial panel inside the UI

## React-specific concepts demonstrated

### Context + reducer shared state
The React app uses a central context/reducer pattern so multiple surfaces can react to the same source of truth.

### Derived values
Counters, visible items, and filter summary are derived instead of manually duplicated.

### `useRef`
The search input can be focused from another control.

### `useImperativeHandle`
The parent can trigger behavior on the activity log, such as scrolling or clearing, through an imperative ref interface.

### Composition
Slot-like composition is represented through React props/children patterns rather than Angular content queries.

## Suggested code reading order

1. `src/store/HelpdeskContext.tsx`
2. `src/components/TicketFilters.tsx`
3. `src/components/TicketList.tsx`
4. `src/components/TicketDetail.tsx`
5. `src/components/ActionLog.tsx`
6. `src/components/SlotCard.tsx`
7. `src/App.tsx`

## Suggested UI walkthrough

1. Observe the ribbon and summary counters.
2. Expand the filters panel.
3. Change the status scope.
4. Toggle high-attention mode.
5. Search for a case or owner.
6. Watch the queue update.
7. Select another work item.
8. Confirm the selected care case updates.
9. Use the parent-triggered actions.
10. Refresh the fake endpoint and check the activity log.

## Key comparison with Angular

- Angular demo: service + Signals + `ViewChild` + `ContentChild`
- React stabilized demo: Context + reducer + derived values + `useRef` + imperative child ref

The visible business story stays intentionally close. The implementation model does not.

## Run locally

```bash
npm install
npm run dev
```
