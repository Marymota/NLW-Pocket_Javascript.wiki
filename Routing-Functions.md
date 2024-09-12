# ‘Create Goal’ - Routing Function

Create a new goal for the week

```jsx
// src > functions > create-goal.ts
// Create functionality

import { db } from '../db'
import { goals } from '../db/schema'

interface CreateGoalsRequest {
  title: string
  desiredWeeklyFrequency: number
}

export async function createGoal({
  title,
  desiredWeeklyFrequency,
}: CreateGoalsRequest) {
  const result = await db
    .insert(goals)
    .values({
      title,
      desiredWeeklyFrequency,
    })
    .returning()

  const goal = result[0]

  return {
    goal,
  }
}
```

# ‘Get Week Pending Goals’

This is an auxiliary query function (’with’ keyword) and can only be executed together with a main query function.

### First Common Table Expression Query ($with) - Get Week Pending Goals

```tsx
import dayjs from 'dayjs'
// Necessary plugin to get the week
import weekOfYear from 'dayjs/plugin/weekOfYear'
import { db } from '../db'
import { goals } from '../db/schema'
import { and, lte, sql } from 'drizzle-orm'

// Return pending goals from the present week
export async function getWeekPendingGoals() {
  // Get present week first and last day 
  const firstDayOfWeek = dayjs().startOf('week').toDate()
  const lastDayOfWeek = dayjs().endOf('week').toDate()

  // First auxiliary query
  const goalsCreatedUpToWeek = db.$with('goals_created_up_to_week').as(
    /* Select all goals where the creation date is
    equal or less than the last day of the current week */
    db
      // Define what elements we want to select
      .select({
        id: goals.id,
        title: goals.title,
        desiredWeeklyFrequency: goals.desiredWeeklyFrequency,
        createdAt: goals.createdAt,
      })
      .from(goals)
      // Drizzle customized conditional queries 'lte'
      .where(lte(goals.createdAt, lastDayOfWeek))
(...)
```

### Second Common Table Expression Query - Completed goals of the week counter

```tsx
// Second Auxiliary query - Counting week completed goals
  const goalCompletionCount = db.$with('goal_completion_count').as(
    db
      // Select all goalCompletions registered data
      .select({
        goalId: goalCompletions.id,
        // Calculate how many times the goal was completed
        completionCount: count(goalCompletions.id),
      })
      .from(goalCompletions)
      .where(
        and(
          // creation date more or equal than firstDayOfWeek
          gte(goalCompleteions.createdAt, firstDayOfWeek),
          // creation date less or equal than lastDayOfWeek
          lte(goalCompletions.createdAt, lastDayOfWeek)
        )
      )
      .groupBy(goalCompletions.goalId)
  )
(...)
}
```

### Main Query - Pending Goals

```tsx
  const pendingGoals = await db
    // Declare the two previous auxiliary functions ($with...)
    .with(goalsCreatedUpToWeek, goalCompletionCount)
    .select({
      id: goalsCreatedUpToWeek.id,
      title: goalsCreatedUpToWeek.title,
      desireWeeklyFrequency: goalsCreatedUpToWeek.desiredWeeklyFrequency,
      /* substitutes 'null' with a default value of 0
      mapWith converts the returned string into a Number */
      completionCount: sql`
        COALESCE(${goalCompletionCount.completionCount}, 0)
      `.mapWith(Number),
    })
    .from(goalsCreatedUpToWeek)
    .leftJoin(
      goalCompletionCount,
      eq(goalCompletionCount.goalId, goalsCreatedUpToWeek.id)
    )

  return {
    pendingGoals,
  }
}
```

<aside>
📖

leftJoin() is the SQL function that permits that we join two tables and get the returned data even when empty. So, even when a user didn’t complete any goal, the requested data will be returned.

</aside>

<aside>
⚠️

Error: “You tried to reference \”<variable>\” field from a subquery, which is a raw SQL field, but it doesn’t have an alias declared.”

Solution: When we use count() or sum() we are aggregating values. In the case where we are using count() inside a common table expression, we will get an error if we do not give it an alias.  `completionCount: *count*(goalCompletions.id).*as*('completionCount')`

</aside>

<aside>
📖

COALESCE() is a SQL function that enables us to use if statements

</aside>

```json
# returned data

{
    "pendingGoals": [
        {
            "id": "zv841s3k90xe5wh70355tgmo",
            "title": "Wake up earlier",
            "desireWeeklyFrequency": 5,
            "completionCount": 1
        },
					(...)
        {
            "id": "rz58nrdclyyjbxgwcsba05sm",
            "title": "Cook meals",
            "desireWeeklyFrequency": 4,
            "completionCount": 0
        }
    ]
}
```
