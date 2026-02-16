---
name: fasthtml-daisyui
description: "Use when building web applications with FastHTML and DaisyUI. Covers app setup, routing, forms, modals, tables, cards, navbars, authentication, and background tasks. Triggers on FastHTML, DaisyUI, Python web UI, or .py files with FastHTML imports."
---

# FastHTML + DaisyUI Skill

## Overview
Build full-stack Python web applications using FastHTML with DaisyUI (Tailwind CSS plugin) for styling. No JavaScript required for most interactive components.

## Documentation References

| Resource | URL | Use For |
|----------|-----|---------|
| FastHTML Docs | https://docs.fastht.ml/ | Core framework, routing, components |
| FastHTML Examples | https://gallery.fastht.ml/ | Real-world examples and patterns |
| DaisyUI Components | https://daisyui.com/components/ | UI component classes and variants |
| DaisyUI LLM Reference | https://daisyui.com/llms.txt | Concise component reference for AI |
| Tailwind CSS | https://tailwindcss.com/docs | Utility classes for spacing, colors |
| Starlette | https://www.starlette.io/ | Request/response handling, middleware |

## Quick Reference

| Task | Approach |
|------|----------|
| App setup | `app = FastHTML(hdrs=daisy_hdrs)` |
| Define route | `@rt('/path')` decorator |
| Form POST | Separate path or use `methods=['POST']` |
| Redirect | `return Redirect('/path')` |
| Background task | `BackgroundTasks().add_task(func, args)` |
| Session access | Add `sess` parameter to route function |
| Auth check | Use `Beforeware` middleware |

## App Setup

```python
from fasthtml.common import *

daisy_hdrs = (
    Link(href='https://cdn.jsdelivr.net/npm/daisyui@5', rel='stylesheet', type='text/css'),
    Script(src='https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4'),
    Link(href='https://cdn.jsdelivr.net/npm/daisyui@5/themes.css', rel='stylesheet', type='text/css')
)

app = FastHTML(hdrs=daisy_hdrs)
rt = app.route

# Routes go here...

serve()
```

## Authentication Pattern

```python
def before(req, sess):
    req.user_id = sess.get('user_id')

bware = Beforeware(before, skip=['/login', '/'])
app = FastHTML(hdrs=daisy_hdrs, before=bware)
```

## Routing Patterns

### GET Route
```python
@rt('/items')
def items_list(req):
    return Html(Head(Title("Items")), Body(...))
```

### POST Route (separate path)
```python
@rt('/items/create', methods=['POST'])
async def create_item(req):
    form = await req.form()
    name = form.get('name')
    # Process...
    return Redirect('/items')
```

### Route with Parameters
```python
@rt('/items/{item_id}')
def item_detail(req, item_id: int):
    item = get_item(item_id)
    return Html(...)
```

### Query Parameters
```python
@rt('/search')
def search(req):
    page = int(req.query_params.get('page', 1))
    query = req.query_params.get('q', '')
```

## Component Patterns

### Page Structure
```python
Html(
    Head(Title("Page Title"), *daisy_hdrs),
    Body(
        Div(cls="navbar bg-base-100 shadow-lg")(...),
        Div(cls="container mx-auto p-8")(...)
    )
)
```

### Navbar with Dropdown
```python
Div(cls="navbar bg-base-100 shadow-lg")(
    Div(cls="flex-1")(
        A("App Name", href="/home", cls="btn btn-ghost text-xl"),
        Div(cls="dropdown")(
            Label("Menu", tabindex="0", cls="btn btn-ghost"),
            Ul(tabindex="0", cls="dropdown-content menu bg-base-100 rounded-box z-10 w-52 p-2 shadow")(
                Li()(A("Option 1", href="/opt1")),
                Li()(A("Option 2", href="/opt2"))
            )
        ),
    ),
    Div(cls="flex-none")(
        Span(f"Welcome, {user['name']}", cls="mr-4"),
        A("Logout", href="/logout", cls="btn btn-outline btn-sm")
    )
)
```

### Card
```python
Div(cls="card bg-base-100 shadow-md")(
    Div(cls="card-body")(
        H2("Card Title", cls="card-title"),
        P("Card content"),
        Div(cls="card-actions justify-end")(
            A("Action", href="/action", cls="btn btn-sm btn-primary")
        )
    )
)
```

### Card Grid
```python
Div(cls="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4")(
    *[card_component(item) for item in items]
)
```

### Form
```python
Form(action="/submit", method="post")(
    Fieldset(cls="fieldset")(
        Label("Field Name", cls="label"),
        Input(name="field", type="text", cls="input input-bordered w-full", required=True),
        Label("Select", cls="label mt-4"),
        Select(name="option", cls="select select-bordered w-full")(
            Option("Option 1", value="1"),
            Option("Option 2", value="2")
        ),
        Label(cls="label cursor-pointer mt-4")(
            Span("Checkbox Label", cls="label-text"),
            Input(type="checkbox", name="check", cls="checkbox ml-2")
        ),
        Div(cls="flex gap-2 mt-6")(
            A("Cancel", href="/back", cls="btn btn-outline flex-1"),
            Button("Submit", cls="btn btn-primary flex-1")
        )
    )
)
```

### Table
```python
Table(cls="table")(
    Thead()(Tr()(Th("Col 1"), Th("Col 2"), Th("Actions"))),
    Tbody()(
        *[Tr()(
            Td(item['col1']),
            Td(item['col2']),
            Td(A("Edit", href=f"/edit/{item['id']}", cls="btn btn-xs btn-outline"))
        ) for item in items]
    )
)
```

### Confirmation Modal
```python
Button("Delete", cls="btn btn-error btn-sm",
       onclick=f"document.getElementById('modal-{item_id}').showModal()"),
Dialog(id=f"modal-{item_id}", cls="modal")(
    Div(cls="modal-box")(
        H3("Confirm Delete", cls="font-bold text-lg"),
        P("Are you sure?", cls="py-4"),
        Div(cls="modal-action")(
            Form(method="dialog")(Button("Cancel", cls="btn")),
            A("Delete", href=f"/delete/{item_id}", cls="btn btn-error")
        )
    )
)
```

### Download Dropdown
```python
Div(cls="dropdown dropdown-end")(
    Label("Download", tabindex="0", cls="btn btn-sm btn-outline"),
    Ul(tabindex="0", cls="dropdown-content menu bg-base-100 rounded-box z-10 w-40 p-2 shadow")(
        *[Li()(A(opt['name'], href=f"/download/{opt['id']}")) for opt in options]
    )
)
```

### Stats Display
```python
Div(cls="grid grid-cols-2 md:grid-cols-4 gap-4")(
    Div(cls="stat bg-base-100 shadow rounded-box")(
        Div("Stat Title", cls="stat-title"),
        Div(f"{value:,}", cls="stat-value text-primary")
    ),
    # More stats...
)
```

### Clickable Stat (Link)
```python
A(href="/destination")(
    Div(cls="stat bg-base-100 shadow rounded-box hover:bg-base-200")(
        Div("Click Me", cls="stat-title"),
        Div(f"{count}", cls="stat-value text-warning")
    )
)
```

### Badge Styles
```python
Span("Primary", cls="badge badge-primary")
Span("Success", cls="badge badge-success")
Span("Warning", cls="badge badge-warning")
Span("Error", cls="badge badge-error")
Span("Ghost", cls="badge badge-ghost")      # Muted/subtle
Span("Outline", cls="badge badge-outline")
```

### File Upload
```python
Form(action="/upload", method="post", enctype="multipart/form-data")(
    Input(type="file", name="file", cls="file-input file-input-bordered w-full"),
    Button("Upload", cls="btn btn-primary mt-4")
)
```

### Textarea
```python
Textarea(name="content", cls="textarea textarea-bordered w-full h-32")("Default value")
```

### Highlighted Text (HTML injection)
```python
# Use NotStr for raw HTML
Div(cls="bg-base-200 p-4 rounded")(NotStr(highlighted_html))
```

## Background Tasks

```python
from starlette.background import BackgroundTasks
from starlette.responses import RedirectResponse

@rt('/process', methods=['POST'])
async def process(req):
    # Setup...
    background = BackgroundTasks()
    background.add_task(process_function, arg1, arg2)
    
    response = RedirectResponse('/result', status_code=303)
    response.background = background
    return response

def process_function(arg1, arg2):
    # Long-running task
    pass
```

## Session Handling

### Login
```python
@rt('/login', methods=['POST'])
async def login(req, sess):
    form = await req.form()
    user = authenticate(form.get('email'), form.get('password'))
    if user:
        sess['user_id'] = user['id']
        return Redirect('/home')
    return Redirect('/?error=invalid')
```

### Logout
```python
@rt('/logout')
def logout(sess):
    sess.clear()
    return Redirect('/')
```

## File Downloads

```python
from starlette.responses import Response

@rt('/download/{file_id}')
def download(req, file_id: int):
    content = get_file_content(file_id)
    return Response(
        content,
        media_type='application/octet-stream',
        headers={'Content-Disposition': f'attachment; filename="file.json"'}
    )
```

## JSON API Response

```python
from starlette.responses import JSONResponse

@rt('/api/data', methods=['POST'])
async def api_endpoint(req):
    body = await req.body()
    data = json.loads(body.decode('utf-8'))
    # Process...
    return JSONResponse({'status': 'ok', 'result': result})
```

## Common Pitfalls

### Redirect Not Working
```python
# ❌ Wrong - returns 200 instead of redirect
return RedirectResponse('/path', status_code=303)

# ✅ Correct for simple redirects
return Redirect('/path')

# ✅ Correct with background tasks
response = RedirectResponse('/path', status_code=303)
response.background = background
return response
```

### POST Route Not Triggering
```python
# ❌ Same path may conflict with GET
@rt('/items')
def get_items(): ...

@rt('/items', methods=['POST'])
def create_item(): ...

# ✅ Use separate paths
@rt('/items')
def get_items(): ...

@rt('/items/create', methods=['POST'])
def create_item(): ...
```

### Headers Not Applied
```python
# ❌ Custom Html() bypasses hdrs injection
@rt('/')
def home():
    return Html(Head(Title("Home")), Body(...))

# ✅ Include headers manually
@rt('/')
def home():
    return Html(Head(Title("Home"), *daisy_hdrs), Body(...))
```

### Checkbox Value
```python
# Checkbox sends 'on' when checked, nothing when unchecked
is_checked = form.get('checkbox_name') == 'on'
```

## Spacing Guidelines

| Class | Use |
|-------|-----|
| `mb-4` | Between elements in a group |
| `mb-6` | Between section title and content |
| `mb-8` | Between major sections |
| `mb-12` | Large visual separation |
| `gap-2` | Between buttons in a row |
| `gap-4` | Between cards in a grid |
| `p-4` | Card/container padding |
| `p-8` | Page container padding |

## Conditional Rendering

```python
# Show/hide based on condition
A("Admin", href="/admin") if is_admin else "",

# Singular/plural
f"{count} {'item' if count == 1 else 'items'}"

# Empty state
Div(...) if items else P("No items yet", cls="text-gray-500")
```

## Helper Function Pattern

```python
def _item_card(item):
    """Reusable card component"""
    return Div(cls="card bg-base-100 shadow-md")(
        Div(cls="card-body")(
            H2(item['name'], cls="card-title"),
            # ...
        )
    )

# Usage in route
Div(cls="grid grid-cols-3 gap-4")(
    *[_item_card(item) for item in items]
)
```

## Our Standards

- Use `cls=` for class attributes (not `class_`)
- Put navbar in every authenticated page
- Use `Redirect()` for simple redirects
- Use `RedirectResponse` when attaching background tasks
- Form buttons: `btn-primary` for main action, `btn-outline` for cancel
- Badge for status: `badge-success` (done), `badge-warning` (pending), `badge-error` (failed)
- Always add `required=True` to mandatory form inputs
- Use `mt-4` or `mt-6` between form fields

## Version Notes

- **DaisyUI 5**: Current version, uses Tailwind CSS 4
- **FastHTML**: Check https://docs.fastht.ml/ for latest API changes
- When in doubt, fetch https://daisyui.com/llms.txt for current component reference

