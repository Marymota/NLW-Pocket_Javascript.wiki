# Routing
- Add goal
- Define goal as completed
- Return week report
- Goals in progress / completed

## ‘Create Goal’ - Routing Function

Create a new goal for the week

[‘Create Goal’ - Routing Function](https://www.notion.so/Create-Goal-Routing-Function-b6a29748c54742c78b85c593235fe12f?pvs=21)

### Validating Request variables type and form

```jsx
// src > server.ts add:
//  Create Route
import z from 'zod'

const app = fastify()

// Create resource with POST
app.post('/goals', async request => {
  // Use Zod library to avoid type validation errors
  // Definition of 'body' for validation
  const createGoalSchema = z.object({
    title: z.string(),
    desiredWeeklyFrequency: z.number().int().min(1).max(7),
  })

  // Validate the 'body' variable
  const body = createGoalSchema.parse(request.body)

  // Call function
  await createGoal({
    title: body.title,
    desiredWeeklyFrequency: body.desiredWeeklyFrequency,
  })
})
```

### Postman

Use P**ostman Desktop** to test routes locally

1. Create a new workspace
2. Create a new blank collection ‘Goals’
3. Add and define a new request ‘Create goal’
    - POST → [http://localhos:3333/goals](http://localhos:3333/goals) → Body → Raw → JSON
    
    ```json
    {
    	"title": "Study a Language",
    	"desiredWeeklyFrequency": 2
    }
    ```
    

### Zod Automatic Type Validation

Since most routes will necessitate to be type validated we can install **fastify** plugin ***Fastify type provider Zod***  to automatize the process.

```tsx
// Install F***astify type provider Zod***
npm i fastify-type-provider-zod

// Change src > http > server.ts adding:
import {
  serializerCompiler,
  validatorCompiler,
  type ZodTypeProvider,
} from 'fastify-type-provider-zod'

const app = fastify().withTypeProvider<ZodTypeProvider>()

// Configure zod library
app.setValidatorCompiler(validatorCompiler)
app.setSerializerCompiler(serializerCompiler)

// Change src > http > server.ts changing the resource syntax:

// Create resource request
app.post(
  '/goals',
  {
    schema: {
      body: z.object({
        title: z.string(),
        desiredWeeklyFrequency: z.number().int().min(1).max(7),
      }),
    },
  },
  async request => {
    const { title, desiredWeeklyFrequency } = request.body

    // Call function
    await createGoal({
      title,
      desiredWeeklyFrequency,
    })
  }
)
```

<aside>
⚠️

Error “Some named imports are only used as types.biome”

Solution: Import ‘ZodTypeProvider’ as **type**

</aside>

# Common Table Expression Queries

## ‘ Get Week Pending Goals’ - Routing Function

Returns pending goals from the present week