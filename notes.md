# Full Stack Test — Complete Reference

> Test: Afford Medical Technologies | June 25, 10AM–1PM | Roll No: 2301921540185
> 

---

## ⚡ Express Backend

### Complete CRUD Template

```jsx
const express = require('express')
const cors = require('cors')
const app = express()
app.use(express.json())
app.use(cors())

let items = []

app.get('/items', (req, res) => {
  res.json(items)
})

app.post('/items', (req, res) => {
  const item = { id: Date.now(), ...req.body }
  items.push(item)
  res.status(201).json(item)
})

app.put('/items/:id', (req, res) => {
  const index = items.findIndex(i => i.id == req.params.id)
  if (index === -1) return res.status(404).json({ error: 'Not found' })
  items[index] = { ...items[index], ...req.body }
  res.json(items[index])
})

app.delete('/items/:id', (req, res) => {
  items = items.filter(i => i.id != req.params.id)
  res.json({ message: 'Deleted' })
})

app.listen(3000, () => console.log('running on 3000'))
```

### What each method does

| Method | Purpose | Example |
| --- | --- | --- |
| GET | Read all | Load users on page open |
| POST | Create new | User submits form |
| PUT | Update existing | User edits profile |
| DELETE | Remove | User clicks delete |

### Critical lines — never forget

- `app.use(express.json())` — lets you read `req.body`
- `app.use(cors())` — allows React to call this API
- `req.params.id` — from URL like `/items/:id`
- `req.body` — from POST/PUT request body
- `Date.now()` — generates unique ID
- Use `==` not `===` for ID comparison (params come as strings)

### Common errors and fixes

| Error | Fix |
| --- | --- |
| `req.body` is undefined | forgot `app.use(express.json())` |
| CORS error in browser | forgot `app.use(cors())` |
| Port 3000 in use | change to 4000 or kill old process |
| Cannot GET /items | route path wrong or server not running |
| `Cannot PUT /items/:id` HTML error | route doesn't exist — check index.js |

---

## ⚛️ React Frontend

### Setup

```bash
npx create-react-app my-app
cd my-app
npm start
# React defaults to 3000, will ask to use 3001 if Express is running
```

### Complete CRUD Template

```jsx
import { useState, useEffect } from 'react'

const API = 'http://localhost:3000/items'

export default function App() {
  const [items, setItems] = useState([])
  const [name, setName] = useState('')

  const fetchItems = () => {
    fetch(API).then(r => r.json()).then(setItems)
  }

  useEffect(() => { fetchItems() }, [])

  const addItem = async () => {
    await fetch(API, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name })
    })
    setName('')
    fetchItems()
  }

  const deleteItem = async (id) => {
    await fetch(`${API}/${id}`, { method: 'DELETE' })
    fetchItems()
  }

  return (
    <div>
      <h1>Items</h1>
      <input value={name} onChange={e => setName(e.target.value)} placeholder="Name" />
      <button onClick={addItem}>Add</button>
      <ul>
        {items.map(item => (
          <li key={item.id}>
            {item.name}
            <button onClick={() => deleteItem(item.id)}>Delete</button>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

### Key patterns

- Always call `fetchItems()` after add/delete to refresh UI
- Input: `value={state}` + `onChange={e => setState(e.target.value)}`
- Lists always need `key={item.id}`
- POST needs `Content-Type: application/json` header
- `useEffect(() => {}, [])` — runs once on mount

---

## 🔀 Git Flow

### Pre-create repo tonight

```bash
# Create repo on GitHub named: 2301921540185
git clone https://github.com/Sidhant0707/2301921540185.git
cd 2301921540185
mkdir q1-backend q2-frontend q3-fullstack

echo "node_modules\n.env\n.DS_Store\nbuild\ndist" > .gitignore

git add .
git commit -m "init structure"
git push origin main
```

### During test — push every 30 min

```bash
git add .
git commit -m "backend routes done"
git push origin main

# Final push
git add .
git commit -m "final submission"
git push origin main
```

---

## 🖥️ Terminal Commands — Full Sequence

```bash
# 1. Enter repo
cd 2301921540185
cd q3-fullstack

# 2. Setup backend
mkdir backend frontend
cd backend
npm init -y
npm install express cors nodemon
# Add to package.json scripts: "dev": "nodemon index.js"
# Create index.js and paste backend template

# 3. Run backend
npm run dev

# 4. Setup frontend (new terminal tab)
cd 2301921540185/q3-fullstack/frontend
npx create-react-app .
npm start
# Replace src/App.js with frontend template

# 5. Push
cd 2301921540185
git add .
git commit -m "full stack done"
git push origin main
```

---

## 🎯 Adapting Template to Any Question

### When question arrives — 3 changes only

1. `items` → your entity (`books`, `tasks`, `products`, `employees`)
2. `name` → your fields (`title`, `price`, `status`, `department`)
3. API URL → match your route (`/books`, `/tasks`)

### Adding a second field (e.g. status)

```jsx
// Add state
const [status, setStatus] = useState('pending')

// Add to JSON.stringify
body: JSON.stringify({ title, status })

// Add input or select
<select value={status} onChange={e => setStatus(e.target.value)}>
  <option value="pending">Pending</option>
  <option value="done">Done</option>
</select>

// Display in list
{item.title} — {item.status}
```

---

## 📋 Sample Questions Solved

### Task Manager

*Entity: task | Fields: title, status*

- Backend: `let tasks = []`, routes at `/tasks`
- Frontend: `[tasks, setTasks]`, `[title, setTitle]`, `[status, setStatus]`

### Product Manager

*Entity: product | Fields: name, price*

- Backend: `let products = []`, routes at `/products`
- Frontend: `[products, setProducts]`, `[name, setName]`, `[price, setPrice]`

### Employee Manager

*Entity: employee | Fields: name, department*

- Backend: `let employees = []`, routes at `/employees`
- Frontend: `[employees, setEmployees]`, `[name, setName]`, `[department, setDepartment]`

### Book Manager ✅ (Dry run — completed in 1.5 hrs)

*Entity: book | Fields: title, author*

- GitHub: https://github.com/Sidhant0707/dry-run-test

---

## ⏱️ Time Budget on Test Day

| Task | Time |
| --- | --- |
| Read question, plan entity + fields | 5 min |
| Express setup + all routes | 25 min |
| Test in Postman | 10 min |
| Push to GitHub | 5 min |
| React setup + App.js | 30 min |
| End to end verify | 10 min |
| Final push | 5 min |
| **Full Stack Total** | **~90 min** |
| DSA | 30-40 min |
| OOP | 20-25 min |
| Git cleanup | 10 min |

> If full stack takes more than 100 min — stop and attempt DSA/OOP. Partial full stack + complete DSA beats complete full stack + blank DSA.
> 

---

## 🌙 Morning Checklist (June 25)

- [ ]  Laptop charged + charger packed
- [ ]  VSCode open with boilerplate folder ready
- [ ]  Postman open
- [ ]  GitHub repo `2301921540185` already created
- [ ]  Node, npm, git verified working
- [ ]  `node_modules` pre-installed in a boilerplate folder
- [ ]  Report by 9:30 AM