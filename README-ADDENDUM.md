# Electric Clojure + React: Implementation Guide

A practical guide for building modern web applications using Electric Clojure for server-client reactivity and React for UI rendering.

## Core Philosophy

**Electric Clojure**: Manages all server-client communication, reactive dataflow, and network transparency. It dissolves the network boundary at the language level.

**React Components**: Handle all local UI rendering, interactions (hover, click, focus), and presentational logic.

This separation leverages each tool's strengths: Electric for the hard problem of distributed state synchronization, React for mature, battle-tested UI rendering.

---

## Mental Model

### Traditional Architecture (REST/GraphQL)
```
[Server] <--HTTP--> [Client State (Redux/Apollo)] <--> [React Components]
         Request/Response    Manual Sync               Props/Events
```

### Electric + React Architecture
```
[Electric Reactive Dataflow spanning Server + Client] <--> [React Components]
              Automatic Sync                                Props/Events
```

With Electric, there's no separate "client state management layer" - reactive values flow from server to client automatically.

---

## Key Principles

### 1. React Components Are Presentational
React components should be pure, stateless presenters that:
- Receive data via props
- Handle local UI events (clicks, hovers, form inputs)
- Don't know where data comes from (server, cache, or local)
- Don't manage network requests

### 2. Electric Manages Data Flow
Electric code should:
- Declare reactive data dependencies (server queries, subscriptions)
- Handle server-side business logic
- Manage client-side UI state (filters, selections, modals)
- Pass data to React components as props

### 3. Co-locate Data Dependencies
Don't hoist all data fetching to the top level. Declare data dependencies where they're needed, just like React hooks.

### 4. Minimize the Boundary Crossing
Pass ClojureScript data structures to React via `clj->js` only at the boundary. Keep Electric's reactive magic in Electric code.

---

## Project Setup

### Dependencies (deps.edn)
```clojure
{:deps
 {com.hyperfiddle/electric {:mvn/version "v2-alpha-latest"}
  com.hyperfiddle/electric-dom {:mvn/version "v2-alpha-latest"}

  ;; React interop
  reagent/reagent {:mvn/version "1.2.0"}  ;; Optional: for easier React interop

  ;; Your React component libraries
  ;; These will be accessed via JS interop
  }}

;; package.json (for npm dependencies)
{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",

    ;; Your React UI libraries
    "recharts": "^2.10.0",
    "@tanstack/react-table": "^8.10.0"
    ;; etc.
  }
}
```

### Project Structure
```
src/
├── app/
│   ├── core.cljc           # Main Electric app
│   ├── components/         # Electric component functions
│   │   ├── dashboard.cljc
│   │   ├── user_profile.cljc
│   │   └── data_table.cljc
│   ├── db/                 # Server-side data access
│   │   ├── queries.clj
│   │   └── subscriptions.clj
│   └── ui/                 # React component wrappers
│       ├── charts.cljs     # Wraps recharts
│       ├── tables.cljs     # Wraps react-table
│       └── forms.cljs      # Wraps form libraries
resources/
└── public/
    └── js/
        └── react-components.js  # Your custom React components
```

---

## Implementation Patterns

### Pattern 1: Wrapping React Components

Electric doesn't render React components directly - you use Electric DOM or wrap via ClojureScript interop.

```clojure
(ns app.ui.charts
  (:require ["recharts" :refer [LineChart Line XAxis YAxis CartesianGrid Tooltip Legend ResponsiveContainer]]))

(defn line-chart
  "Wrapper for Recharts LineChart"
  [{:keys [data width height]}]
  [:> ResponsiveContainer {:width (or width "100%")
                          :height (or height 400)}
   [:> LineChart {:data (clj->js data)}
    [:> CartesianGrid {:strokeDasharray "3 3"}]
    [:> XAxis {:dataKey "name"}]
    [:> YAxis]
    [:> Tooltip]
    [:> Legend]
    [:> Line {:type "monotone"
              :dataKey "value"
              :stroke "#8884d8"}]]])
```

### Pattern 2: Electric Component Using React

```clojure
(ns app.components.dashboard
  (:require
   [hyperfiddle.electric :as e]
   [hyperfiddle.electric-dom2 :as dom]
   [app.ui.charts :as charts]
   [app.db.queries :as db]))

(e/defn SalesChart []
  (let [sales-data (e/server
                     ;; Real-time subscription to sales data
                     (db/watch-sales-over-time))]
    (e/client
      ;; Render React component with Electric reactive data
      (dom/div
        (charts/line-chart {:data sales-data
                           :height 300})))))
```

### Pattern 3: React Component with Electric Interactivity

```clojure
(e/defn InteractiveDataTable []
  (let [;; Server-side reactive query
        all-users (e/server (db/watch-users))

        ;; Client-side UI state
        filter-text (e/client (atom ""))
        sort-column (e/client (atom :name))
        sort-direction (e/client (atom :asc))

        ;; Reactive derived data
        filtered-users (e/client
                         (let [text @filter-text
                               users all-users]
                           (filter #(str/includes?
                                      (str/lower-case (:name %))
                                      (str/lower-case text))
                                   users)))

        sorted-users (e/client
                       (let [col @sort-column
                             dir @sort-direction
                             users filtered-users]
                         (sort-by col (if (= dir :asc) compare (comp - compare)) users)))]

    (e/client
      (dom/div
        ;; Filter input
        (dom/input
          {:type "text"
           :placeholder "Filter by name..."
           :value @filter-text
           :on-input #(reset! filter-text (-> % .-target .-value))})

        ;; React table component
        (ui/data-table
          {:data sorted-users
           :columns [{:id :name :header "Name" :accessorKey "name"}
                    {:id :email :header "Email" :accessorKey "email"}
                    {:id :role :header "Role" :accessorKey "role"}]
           :onSort (fn [column direction]
                    (reset! sort-column (keyword column))
                    (reset! sort-direction (keyword direction)))})))))
```

### Pattern 4: Co-located Data Dependencies

Each component declares its own data needs - no prop drilling required.

```clojure
(e/defn UserProfileSection [user-id]
  ;; Data fetched right where it's needed
  (let [user (e/server (db/get-user user-id))
        posts (e/server (db/watch-user-posts user-id))
        followers (e/server (db/watch-followers user-id))]
    (e/client
      (dom/div
        (ui/user-header {:user user})
        (ui/user-stats {:followers (count followers)
                       :posts (count posts)})
        (ui/post-list {:posts posts})))))

(e/defn App []
  (let [route (e/client (atom {:page :profile :user-id 123}))]
    (e/client
      (dom/div
        (case (:page @route)
          :profile (UserProfileSection (:user-id @route))
          :dashboard (Dashboard)
          (Home))))))
```

### Pattern 5: Global vs Local State

```clojure
(e/defn App []
  ;; GLOBAL STATE - hoisted to top level
  (let [current-user (e/server (db/get-current-user))
        theme (e/client (atom :dark))
        notifications (e/server (db/watch-notifications))]

    (e/client
      (dom/div {:class (str "theme-" (name @theme))}
        ;; Pass only truly global state down
        (NavBar {:user current-user
                :notifications notifications
                :theme theme})

        ;; Page components fetch their own data
        (router/current-page current-user)))))

(e/defn DashboardPage [current-user]
  ;; LOCAL STATE - declared where needed
  (let [date-range (e/client (atom {:start (js/Date.) :end (js/Date.)}))
        stats (e/server
                (db/get-dashboard-stats
                  (:id current-user)
                  @date-range))]
    (e/client
      (dom/div
        (ui/date-range-picker
          {:value @date-range
           :onChange #(reset! date-range %)})
        (ui/stats-grid {:data stats})))))
```

---

## State Management Decision Tree

Use this to decide where state should live:

```
Is this state needed by multiple unrelated components?
├─ YES → Hoist to nearest common ancestor (or top-level App)
└─ NO → Keep it local to the component

Does this state trigger server-side computation?
├─ YES → Use Electric reactive values (e/server)
└─ NO → Use client atoms (e/client (atom ...))

Is this state purely for UI (dropdown open, hover state)?
├─ YES → Keep in React component (useState) or Electric client atom
└─ NO → It's probably data that should come from server

Should this state persist across route changes?
├─ YES → Hoist to App level
└─ NO → Keep in page/component level
```

---

## Common Patterns

### Real-time Dashboard
```clojure
(e/defn Dashboard []
  (let [metrics (e/server
                  ;; Subscribes to real-time metrics stream
                  (db/watch-metrics))
        time-range (e/client (atom :last-24h))]
    (e/client
      (dom/div
        (ui/time-range-selector
          {:value @time-range
           :onChange #(reset! time-range %)})

        (dom/div {:class "metrics-grid"}
          (ui/metric-card
            {:title "Active Users"
             :value (:active-users metrics)
             :trend (:user-trend metrics)})

          (ui/metric-card
            {:title "Revenue"
             :value (:revenue metrics)
             :trend (:revenue-trend metrics)})

          (charts/line-chart
            {:data (:timeseries metrics)
             :height 400}))))))
```

### Form with Server Validation
```clojure
(e/defn UserForm [user-id]
  (let [user (e/server (db/get-user user-id))
        form-data (e/client (atom user))
        errors (e/server
                 ;; Server validates as user types
                 (validate-user @form-data))]
    (e/client
      (ui/form
        {:initialValues user
         :onSubmit (fn [values]
                    (e/server
                      (db/update-user! user-id values)))
         :errors errors}

        (ui/text-input {:name "name" :label "Name"})
        (ui/text-input {:name "email" :label "Email"})
        (ui/select {:name "role" :label "Role"
                   :options ["admin" "user" "guest"]})))))
```

### List with Optimistic Updates
```clojure
(e/defn TodoList []
  (let [todos (e/server (db/watch-todos))
        optimistic-todos (e/client (atom todos))]

    ;; Update optimistic state immediately, server syncs in background
    (e/client
      (dom/div
        (ui/todo-input
          {:onAdd (fn [text]
                   ;; Optimistic update
                   (swap! optimistic-todos conj {:id (random-uuid)
                                                  :text text
                                                  :done false
                                                  :optimistic true})
                   ;; Server update
                   (e/server (db/add-todo! text)))})

        (ui/todo-list
          {:items @optimistic-todos
           :onToggle (fn [id]
                      (swap! optimistic-todos
                             (fn [todos]
                               (map #(if (= (:id %) id)
                                      (update % :done not)
                                      %)
                                    todos)))
                      (e/server (db/toggle-todo! id)))
           :onDelete (fn [id]
                      (swap! optimistic-todos
                             (fn [todos]
                               (remove #(= (:id %) id) todos)))
                      (e/server (db/delete-todo! id)))})))))
```

### Modal/Dialog Pattern
```clojure
(e/defn App []
  (let [modal-state (e/client (atom nil))]  ; nil | {:type :edit-user :data {...}}
    (e/client
      (dom/div
        (UserList {:onEdit #(reset! modal-state {:type :edit-user :data %})})

        ;; Conditionally render modal
        (when-let [modal @modal-state]
          (case (:type modal)
            :edit-user
            (EditUserModal
              {:user (:data modal)
               :onClose #(reset! modal-state nil)
               :onSave (fn [user]
                        (e/server (db/update-user! user))
                        (reset! modal-state nil))})))))))
```

---

## Performance Considerations

### 1. Minimize Data Transfer
```clojure
;; ❌ BAD - sends entire dataset to client
(e/defn BadTable []
  (let [all-users (e/server (db/get-all-users))]  ; 10,000 users
    (e/client
      (ui/table {:data all-users}))))

;; ✅ GOOD - paginate on server
(e/defn GoodTable []
  (let [page (e/client (atom 1))
        page-size (e/client (atom 50))
        users (e/server
                (db/get-users-page @page @page-size))]
    (e/client
      (ui/table
        {:data users
         :page @page
         :pageSize @page-size
         :onPageChange #(reset! page %)}))))
```

### 2. Debounce Expensive Operations
```clojure
(e/defn SearchResults []
  (let [query (e/client (atom ""))
        debounced-query (e/client
                          ;; Only search after 300ms of no typing
                          (debounce @query 300))
        results (e/server
                  (when (> (count debounced-query) 2)
                    (db/search debounced-query)))]
    (e/client
      (dom/div
        (ui/search-input
          {:value @query
           :onChange #(reset! query %)})
        (ui/results-list {:items results})))))
```

### 3. Memoize Expensive Computations
```clojure
(e/defn AnalyticsDashboard []
  (let [raw-data (e/server (db/watch-analytics))

        ;; Expensive computation - memoize it
        processed-data (e/client
                         (memoize
                           (fn [data]
                             (expensive-data-processing data))))

        results (e/client (processed-data raw-data))]
    (e/client
      (ui/charts {:data results}))))
```

---

## Testing Strategy

### Unit Testing Electric Components
```clojure
(ns app.components.dashboard-test
  (:require
   [clojure.test :refer [deftest is testing]]
   [hyperfiddle.electric :as e]
   [app.components.dashboard :as dashboard]))

(deftest dashboard-filters-data
  (testing "Dashboard correctly filters by date range"
    ;; Mock server data
    (with-redefs [db/get-dashboard-stats (fn [user-id date-range]
                                           {:users 100 :revenue 5000})]
      ;; Test component logic
      (let [result (dashboard/calculate-metrics
                     {:start "2024-01-01" :end "2024-01-31"})]
        (is (= 100 (:users result)))))))
```

### Integration Testing with React
```clojure
(ns app.integration-test
  (:require
   [clojure.test :refer [deftest is]]
   ["@testing-library/react" :as rtl]
   [app.core :as app]))

(deftest full-flow-test
  (testing "User can filter and sort table"
    (let [container (rtl/render (app/App))]
      ;; Type in search box
      (rtl/fireEvent.change
        (rtl/getByPlaceholderText container "Search...")
        #js {:target #js {:value "john"}})

      ;; Check filtered results appear
      (is (rtl/getByText container "John Doe")))))
```

---

## Debugging Tips

### 1. Inspect Reactive Values
```clojure
(e/defn Component []
  (let [data (e/server (db/get-data))]
    (e/client
      ;; Log reactive values as they change
      (prn "Data updated:" data)
      (ui/display {:data data}))))
```

### 2. Track Client/Server Boundaries
```clojure
(e/defn Component []
  (let [_ (e/server (prn "SERVER: Fetching data"))
        data (e/server (db/get-data))
        _ (e/client (prn "CLIENT: Received data" data))]
    (e/client
      (ui/display {:data data}))))
```

### 3. React DevTools
React DevTools work normally for inspecting React component props and state. Use them to verify data is reaching your React components correctly.

### 4. Network Tab
Watch WebSocket traffic to see what Electric is sending between client and server.

---

## Migration Strategy

If migrating from an existing React + REST/GraphQL app:

### Phase 1: Add Electric Incrementally
1. Keep existing React app
2. Add Electric for one feature (e.g., real-time notifications)
3. Compare complexity and performance

### Phase 2: Replace State Management
1. Identify Redux/Apollo queries that fetch server data
2. Replace with Electric reactive queries
3. Keep React components unchanged (they just get props)

### Phase 3: Optimize
1. Move more logic to Electric
2. Remove unnecessary client-side state management
3. Simplify component tree (less prop drilling)

---

## Gotchas and Limitations

### 1. ClojureScript/React Interop
- Use `clj->js` to convert ClojureScript data to JavaScript objects for React
- Use `js->clj` sparingly (it's expensive)
- Prefer passing simple data structures

### 2. React Component Lifecycle
- Electric manages reactivity, not React lifecycle hooks
- Avoid `useEffect` for data fetching (use Electric instead)
- Use `useEffect` only for DOM side effects (animations, focus, etc.)

### 3. WebSocket Requirements
- Electric requires persistent WebSocket connection
- Plan for connection drops and reconnection
- Test on mobile networks

### 4. Scaling Considerations
- Each user maintains a WebSocket connection
- Plan for horizontal scaling early
- Monitor connection count and memory usage

### 5. Error Boundaries
- Set up React Error Boundaries to catch React rendering errors
- Electric errors need separate handling
- Plan your error recovery strategy

---

## Resources

### Official Documentation
- Electric Clojure: https://github.com/hyperfiddle/electric
- Electric Examples: https://github.com/hyperfiddle/electric/tree/master/examples

### Community
- Clojurians Slack: #hyperfiddle channel
- ClojureVerse: Electric Clojure discussions

### Learning Path
1. Start with Electric tutorial (build a simple todo app)
2. Add one React component (e.g., a chart library)
3. Build a real-time dashboard
4. Experiment with complex reactive dataflow

---

## Quick Reference

### Electric Syntax
```clojure
(e/defn ComponentName [props])          ; Define Electric component
(e/server (server-side-code))          ; Runs on server
(e/client (client-side-code))          ; Runs on client
(e/for [item items] (Component item))  ; Reactive for loop
```

### State Management
```clojure
(e/client (atom initial-value))        ; Client-side mutable state
(e/server (db/watch-table))            ; Server-side reactive query
@atom-or-reactive-value                ; Dereference reactive value
(reset! atom new-value)                ; Update atom
(swap! atom update-fn)                 ; Update atom with function
```

### React Interop
```clojure
(dom/div (ui/react-component props))   ; Render React component
(clj->js clojure-map)                  ; Convert to JS object
[:> ReactComponent {:prop "value"}]    ; Hiccup-style React (via Reagent)
```

---

## Example Project Checklist

- [ ] Set up Electric project with proper deps.edn
- [ ] Install React and chosen component libraries via npm
- [ ] Create wrapper functions for React components
- [ ] Define Electric components that use React wrappers
- [ ] Set up proper project structure (components/, db/, ui/)
- [ ] Implement global state at App level
- [ ] Implement co-located data dependencies in sub-components
- [ ] Add error boundaries and error handling
- [ ] Test WebSocket connection handling
- [ ] Profile and optimize data transfer
- [ ] Document component API and data flow
- [ ] Set up deployment pipeline

---

## Next Steps

1. **Start Small**: Build a simple dashboard with one chart
2. **Add Interactivity**: Add filters, sorting, pagination
3. **Go Real-time**: Subscribe to live data updates
4. **Scale Complexity**: Add more pages, components, features
5. **Measure**: Profile performance, monitor WebSocket usage
6. **Iterate**: Refine patterns based on what works

The goal is to leverage Electric's paradigm-shifting approach to distributed reactivity while using React's mature ecosystem for UI rendering. This combination gives you both innovation and pragmatism.
