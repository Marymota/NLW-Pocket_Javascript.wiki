# Server

### Node and dependencies

```bash
# get node version
	node -v 
# Install -> https://nodejs.org/en/download/prebuilt-installer/current
# Create and enter folder 'server' and initiate a Node project
	# Create the 'package.json
	npm init -y                       
# Install typescript
	npm i typescript -D
# Run a typescript script .bin/tsc and create a tsconfig.json
	npx tsc --init

# Go to: https://github.com/tsconfig/bases/tree/main/bases 
# and copy the base correspondent to your node version to the tsconfig.json

# Integration between Node and Typescript @types/nodes
# tsx converts ts into js and runs it imperceptibly 
npm i @types/node tsx -D     
```

<aside>
💡

Typescript will be used in development mode only since NodeJs do not understand it. All typescript code will be converted to Javascript before production. 

</aside>

### Create the server

```bash
# Create src/http/server.ts
# Add for testing:
  console.log(’Hello World”)
  
# Change the “scripts”: { (”test”…) } in package.json
# The 'watch'keyword keeps the server running and updating changes
  “dev”: “tsx watch src/http/server.ts”

# Execute server
	npm run dev
```

### Fastify framework

```bash
# Install the Fastify framework
	npm i fastify
	
# src > http > server.ts
	# import fastify
	import fastify from "fastify";
	
	# Create a fastify application
	const app = fastify()
	
	# Listen to the app port
	app.listen({                 # returns a promise
		port: 3333, 
	}).then(() => {              # wait execution
		console.log('HTTP server running')
	})               
```

### Biome format code tool

```bash
# install
	npm i -D --save-exact @biomejs/biome
	
# install biome vscode extension

# biome settings.json
	{
  "$schema": "./node_modules/@biomejs/biome/configuration_schema.json",
  "organizeImports": {
    "enabled": true
  },
  "formatter": {
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 80
  },
  "javascript": {
    "formatter": {
      "arrowParentheses": "asNeeded",
      "jsxQuoteStyle": "double",
      "quoteStyle": "single",
      "semicolons": "asNeeded",
      "trailingCommas": "es5"
    }
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true
    }
  },
  "files": {
    "ignore": [
      "node_modules"
    ]
  }
}

# Create a settings.json to your workstation and add:
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": 'biomejs.biome'
}
```

# Database

## Docker

```bash
# Link: https://docs.docker.com/engine/install/debian/

# Set up Docker's apt repository.
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

# To install the latest version, run:
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
 
# Verify that the installation is successful by running the hello-world image:
sudo docker run hello-world
```

### Dockerfile

```bash
# Describe the necessary services and convert them into docker containers

# name
name: pocket-js-server

# services
services:
  pg:
    image: bitnami/postgresql:13.16.0   # DockerHub open image
    ports:                              # Redirection of ports
      - '5432:5432'
    environment:                        # environment variables
      - POSTGRES_USER=docker
      - POSTGRES_PASSWORD=docker
      - POSTGRES_DB=inorbit

# Initiate container		
docker compose up -d

# Confirm container is running
docker ps
```

<aside>
🚫

Error: "permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get "http://%2Fvar%2Frun%2Fdocker.sock/v1.46/containers/json?all=1&filters=%7B%22label%22%3A%7B%22com.docker.compose.config-hash%22%3Atrue%2C%22com.docker.compose.project%3Dpocket-js-server%22%3Atrue%7D%7D": dial unix /var/run/docker.sock: connect: permission denied"

$> sudo setfacl --modify user:<username>:rw /var/run/docker.sock

</aside>

## Drizzle Object Relation Mapping library

Work with a database in a easy manner

```bash
# Install
npm i drizzle-orm

npm i drizzle-kit -D

# Create a drizzle.config.ts
import { defineConfig } from 'drizzle-kit'
export default defineConfig({
	schema: "./schema.ts",
	out: './.migrations',
	dialect: 'postgresql',
	dbCredentials: {
		# 'postgresql://<user>:<password>@localhost:<port>/<db name>'
		url: process.env.DATABASE_URL
	},
})

# create an .env file with the variables
DATABASE_URL="postgresql://docker:docker@localhost:5432/inorbit"

# Add to package.json "scripts:":
"dev": "tsx watch --env-file .env src/http/server.ts"
# so that it will get the variables from the .env file
```

<aside>
⚠️

Error: drizzle.config.ts gives a warning that the env variable may not exist

Solution: Install a library for data validation ***Zod***

</aside>

```bash
# Install Zod library
npm i zod

# Create a src > env.ts and add:
import z from 'zod'

const envSchema = z.object({
 DATABASE_URL: z.string().url(),
})

export const env = envSchema.parse(process.env)

#------------------------------------------------------------------------#
# process.env its where the variables are stored                         #
# parse verifies if the .env variables are following the defined format: #
# DATABASE_URL: z.string().url()                                         #
#------------------------------------------------------------------------#

# New drizzle.config.ts
import { defineConfig } from 'drizzle-kit'
import { env } from './src/env'              # changed

export default defineConfig({
  schema: './schema.ts',
  out: './.migrations',
  dialect: 'postgresql',
  dbCredentials: {
    url: env.DATABASE_URL,                   # changed
  },
})
```

- Create src > /db > schema.ts
    - This way our database will be ready to receive tables
- Add the schema.ts path to drizzle.config.ts
    
    `schema: './src/db/schema.ts',`
    

### Create first Table ‘Goals’

```bash
# src > db > schema.ts

import { pgTable, text, integer, timestamp } from 'drizzle-orm/pg-core'

export const goals = pgTable('goals', {
  id: text('id').primaryKey(),
  title: text('title').notNull(),
  desiredWeeklyFrequency: integer('desired_weekly_frequency').notNull(),
  createdAt: timestamp('created_at', { withTimezone: true })
    .notNull()
    .defaultNow(),
})

# Install postgres
npm i postgres

# Generate SQL code with table instructions
npx drizzle-kit generate

# Create tables
npx drizzle-kit migrate

# Open a UI to navigate your database
npx drizzle-kit studio
```

<aside>
⚠️

Error: “To connect to Postgres database - please install either of 'pg', 'postgres', '@neondatabase/serverless' or '@vercel/postgres' drivers”

Solution: Install the postgres driver

</aside>

With ‘**generate**’ a .migrations > meta > <file name>.sql file is created with the SQL code necessary for the creation of a table with the requested elements.

Then with ‘**migrate**’ a table is already created in our database

Use ‘**studio**’ to navigate your database (confirm that your docker container is running or you will receive an error when trying to access the given link)

### Create second  Table ‘Goals’

```bash
# src > db > schema.ts

export const goals = pgTable('goals', { (...) })

export const goalCompletions = pgTable('goal_completions', {
  id: text('id').primaryKey(),
  goalId: text('goal_id')
    .references(() => goals.id)
    .notNull(),
  createdAt: timestamp('created_at', { withTimezone: true })
    .notNull()
    .defaultNow(),
})

# Generate SQL code with table instructions
npx drizzle-kit generate

# Create tables
npx drizzle-kit migrate
```

### Generated SQL

```sql
# 0000
CREATE TABLE IF NOT EXISTS "goals" (
	"id" text PRIMARY KEY NOT NULL,
	"title" text NOT NULL,
	"desired_weekly_frequency" integer NOT NULL,
	"created_at" timestamp with time zone DEFAULT now() NOT NULL
);

# 0001
CREATE TABLE IF NOT EXISTS "goal_completions" (
	"id" text PRIMARY KEY NOT NULL,
	"goal_id" text NOT NULL,
	"created_at" timestamp with time zone DEFAULT now() NOT NULL
);
--> statement-breakpoint
DO $$ BEGIN
 ALTER TABLE "goal_completions" ADD CONSTRAINT "goal_completions_goal_id_goals_id_fk" FOREIGN KEY ("goal_id") REFERENCES "public"."goals"("id") ON DELETE no action ON UPDATE no action;
EXCEPTION
 WHEN duplicate_object THEN null;
END $$;
```

We will install a library that generates unique IDs automatically. This will be necessary to avoid errors and warnings from Typescript later. 

This generation happens in javascript so it will not be detected by drizzle and do not require a new migration.

```bash
# Install paralleldrive
npm i @paralleldrive/cuid2

# Import the library
import { createId } from '@paralleldrive/cuid2'

# Add a custom function to all Id table elements
id: text('id').primaryKey().$defaultFn(() => createId())
```

<aside>
💡

IDs can be text, and integer or any other type. 

CUID2 is just one of the many algorithms that can be use to generate unique IDs.

</aside>

## Create a Seed

```jsx
# src > db > index.ts
# Create database connection
import { drizzle } from 'drizzle-orm/postgres-js'
import postgres from 'postgres'
import dayjs from 'dayjs'

# Because ./schema has many exports, we use *
# to get all of them and add it to one variable schema
import * as schema from './schema'
import { env } from '../env'

# Create connection
export const client = postgres(env.DATABASE_URL)

# Export the connection as a variable
# Logger will log all the queries made to the database in the terminal
export const db = drizzle(client, { schema, logger: true })

```

We can install a library to simplify working with dates like **daysjs**: `npm i dayjs`

```jsx
# src > db > seed.ts
# File that fills the database with default testing data
import { db } from '.'
import { goalCompletions, goals } from './schema'

# Create a seed() asynchronous function
async function seed() {
  # Clean database tables
  await db.delete(goalCompletions)
  await db.delete(goals)

	# Insert values
	const result = await db   # Save inserted data in a variable result
    .insert(goals)
    .values([
      { title: 'Wake up earlier', desiredWeeklyFrequency: 5 },
      { title: 'Exercise', desiredWeeklyFrequency: 3 },
      { title: 'Read', desiredWeeklyFrequency: 7 },
    ])
    .returning()          # Return the inserted data

  const startOfWeek = dayjs().startOf('week')

  await db.insert(goalCompletions).values([
    { goalId: result[0].id, createdAt: startOfWeek.toDate() }, # today
    { goalId: result[1].id, createdAt: startOfWeek.add(1, 'day').toDate() }, # tomorrow
  ])
}
# finally finishes the function even if there is an error
seed().finally(() => {
  client.end()
})

# > package.json add:
"scripts": { (...) "seed": "tsx --env-file .env src/db/seed.ts" }

# Update tables -> npm run seed
# Show db -> npx drizzle-kit studio

```