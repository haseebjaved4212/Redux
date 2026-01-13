# Understanding Redux Architecture

This guide explains how Redux works in a React application, illustrating the flow of data and how to implement it using **Redux Toolkit** (the standard way to write Redux logic).

## 🔄 The Redux Data Flow

Redux enforces a **unidirectional data flow**. This means data lives in a single source of truth (the **Store**) and can only be updated in a specific way.

### The Big Picture
1.  **View (UI)**: Dispatches an **Action**.
2.  **Action**: Describes *what* happened (e.g., "User clicked button").
3.  **Reducer**: Takes the current state and the action, and decides how to update the state.
4.  **Store**: Holds the updated state.
5.  **View (UI)**: Subscribes to the store and re-renders with the new data.

### Visual Diagram

```mermaid
graph TD
    User["👤 User Interaction"] -->|Click/Type| UI["🖥️ React Component"]
    UI -->|Dispatch Action| Action["📦 Action\n{type: 'counter/increment'}"]
    
    subgraph Redux Store
        Reducer["⚙️ Reducer Function\n(Current State + Action => New State)"]
        State["💾 Global State\n{ value: 1 }"]
    end
    
    Action --> Reducer
    Reducer -->|Updates| State
    State -->|Selector| UI
    
    style User fill:#f9f,stroke:#333,stroke-width:2px
    style UI fill:#61dafb,stroke:#333,stroke-width:2px,color:black
    style Redux Store fill:#764abc,stroke:#333,stroke-width:2px,color:white
```

---

## 🛠️ Core Concepts

### 1. The Store
The centralized "brain" of your application. It holds the entire state tree.
- **Rule**: There is only **one** store in a Redux app.

### 2. Actions
Plain JavaScript objects that describe an event.
- **Rule**: Must have a `type` property.
- **Payload**: Optional data attached to the action.
```javascript
const incrementObj = { type: 'counter/increment' };
const addTodoObj = { type: 'todos/add', payload: 'Learn Redux' };
```

### 3. Reducers
Pure functions that calculate the new state.
- **Formula**: `(state, action) => newState`
- **Rule**: Never mutate the state directly! (Redux Toolkit handles this for you using Immer).

---

## 💻 Implementation Guide (Redux Toolkit)

Here is how we typically structure Redux in a modern project.

### Step 1: Create a Slice (`userSlice.js`)
A "slice" contains the reducer logic and actions for a single feature.

```javascript
import { createSlice } from '@reduxjs/toolkit';

const initialState = {
  name: 'Guest',
  isLoggedIn: false,
};

const userSlice = createSlice({
  name: 'user',
  initialState,
  reducers: {
    login: (state, action) => {
      // Redux Toolkit allows us to write "mutating" logic in reducers.
      // It doesn't actually mutate the state because it uses the Immer library.
      state.name = action.payload;
      state.isLoggedIn = true;
    },
    logout: (state) => {
      state.name = 'Guest';
      state.isLoggedIn = false;
    },
  },
});

export const { login, logout } = userSlice.actions;
export default userSlice.reducer;
```

### Step 2: Configure the Store (`store.js`)
Combine your slices into the main store.

```javascript
import { configureStore } from '@reduxjs/toolkit';
import userReducer from './features/user/userSlice';

export const store = configureStore({
  reducer: {
    user: userReducer,
  },
});
```

### Step 3: Provide the Store
Wrap your app with the `<Provider>`.

```javascript
import { Provider } from 'react-redux';
import { store } from './redux/store';

ReactDOM.createRoot(document.getElementById('root')).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

### Step 4: Use in Components

#### Reading Data (`useSelector`)
```javascript
import { useSelector } from 'react-redux';

const Navbar = () => {
  const user = useSelector((state) => state.user);
  return <div>Welcome, {user.name}</div>;
};
```

#### Dispatching Actions (`useDispatch`)
```javascript
import { useDispatch } from 'react-redux';
import { login } from './features/user/userSlice';

const LoginButton = () => {
  const dispatch = useDispatch();
  
  return (
    <button onClick={() => dispatch(login('Alice'))}>
      Log In
    </button>
  );
};
```

---

## 🚀 Summary Checklist

1.  [ ] **Create Store**: setup `configureStore`.
2.  [ ] **Create Slice**: define state and reducers with `createSlice`.
3.  [ ] **Wrap App**: use `<Provider store={store}>`.
4.  [ ] **Read State**: use `useSelector(state => state.value)`.
5.  [ ] **Update State**: use `dispatch(action())`.
