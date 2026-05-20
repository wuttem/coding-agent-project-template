# Coding Style - Immutability & File Organization

## Immutability (CRITICAL)

ALWAYS create new objects, NEVER mutate existing ones:

```typescript
// WRONG: Mutation
function updateUser(user: User, name: string): User {
  user.name = name
  return user
}

// CORRECT: Immutability
function updateUser(user: User, name: string): User {
  return { ...user, name }
}
```

```typescript
// WRONG: Array mutation
items.push(newItem)
items.splice(index, 1)

// CORRECT: Immutable array operations
const newItems = [...items, newItem]
const filteredItems = items.filter((_, i) => i !== index)
```

```python
# WRONG: Dict mutation
user['name'] = new_name

# CORRECT: Create new dict
updated_user = {**user, 'name': new_name}
```

## File Organization

### Many Small Files > Few Large Files

- **Typical file size:** 200-400 lines
- **Maximum file size:** 800 lines
- **If exceeding 400 lines:** Consider splitting

### File Size Guidelines

| Size | Action |
|------|--------|
| < 200 lines | Good - focused and cohesive |
| 200-400 lines | Ideal - well-structured |
| 400-600 lines | Review - look for split opportunities |
| 600-800 lines | Warning - should likely be split |
| > 800 lines | Critical - must be refactored |

### Organize by Feature, Not Type

```
# WRONG: Organized by type
components/
  button.component.ts
  user-card.component.ts
services/
  button.service.ts
  user.service.ts

# CORRECT: Organized by feature
features/
  button/
    button.component.ts
    button.service.ts
  user/
    user-card.component.ts
    user.service.ts
```

## Function Size

- **Target:** < 30 lines per function
- **Maximum:** 50 lines
- **If exceeding:** Extract helper functions

```typescript
// WRONG: Large function
function processOrder(order: Order) {
  // 80 lines of code doing everything
}

// CORRECT: Small, focused functions
function processOrder(order: Order) {
  validateOrder(order)
  const total = calculateTotal(order)
  const discount = applyDiscounts(order, total)
  return createInvoice(order, discount)
}
```

## Nesting Depth

- **Maximum:** 4 levels of nesting
- **Use early returns** to reduce nesting

```typescript
// WRONG: Deep nesting
function processUser(user: User) {
  if (user) {
    if (user.isActive) {
      if (user.hasPermission) {
        if (user.verified) {
          // do something
        }
      }
    }
  }
}

// CORRECT: Early returns
function processUser(user: User) {
  if (!user) return
  if (!user.isActive) return
  if (!user.hasPermission) return
  if (!user.verified) return
  
  // do something
}
```

## Error Handling

Always handle errors explicitly:

```typescript
// CORRECT: Comprehensive error handling
async function fetchData(url: string): Promise<Data> {
  try {
    const response = await fetch(url)
    
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`)
    }
    
    return await response.json()
  } catch (error) {
    console.error('Fetch failed:', error)
    throw new Error('Failed to fetch data')
  }
}
```

```python
# CORRECT: Django error handling
def get_invoice(request, invoice_id):
    try:
        invoice = Invoice.objects.get(pk=invoice_id)
    except Invoice.DoesNotExist:
        raise Http404("Invoice not found")
    except Exception as e:
        logger.error(f"Error fetching invoice {invoice_id}: {e}")
        raise
    return invoice
```

## Input Validation

Always validate external input:

```typescript
// TypeScript with Zod
import { z } from 'zod'

const CreateInvoiceSchema = z.object({
  amount: z.number().positive(),
  clientId: z.string().uuid(),
  dueDate: z.string().datetime()
})

function createInvoice(input: unknown) {
  const validated = CreateInvoiceSchema.parse(input)
  // proceed with validated data
}
```

```python
# Django with serializers
class InvoiceSerializer(serializers.Serializer):
    amount = serializers.DecimalField(max_digits=10, decimal_places=2)
    client_id = serializers.UUIDField()
    due_date = serializers.DateTimeField()
    
    def validate_amount(self, value):
        if value <= 0:
            raise serializers.ValidationError("Amount must be positive")
        return value
```

## Code Quality Checklist

Before completing any task:

- [ ] No mutation patterns (use spread operator)
- [ ] Functions are < 50 lines
- [ ] Files are < 800 lines
- [ ] Nesting depth < 4 levels
- [ ] Proper error handling with try/catch
- [ ] Input validation for external data
- [ ] No console.log/print statements in production code
- [ ] No hardcoded values (use constants/config)
