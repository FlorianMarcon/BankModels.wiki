# Tâches régulières

## Recherches

### node-schedule

[Lien](https://www.npmjs.com/package/node-schedule)

- [x] Typescript

### node-cron

[Lien](https://www.npmjs.com/package/node-cron)

- [x] Typescript

## Cron

[Tutorials](https://scotch.io/tutorials/nodejs-cron-jobs-by-examples)

    # ┌───────────── minute (0 - 59)
    # │  ┌───────────── hour (0 - 23)
    # │  │ ┌───────────── day of the month (1 - 31)
    # │  │ │  ┌───────────── month (1 - 12)
    # │  │ │  │ ┌───────────── day of the week (0 - 6) (Sunday to Saturday;
    # │  │ │  │ │                                   7 is also Sunday on some systems)
    # │  │ │  │ │
    # │  │ │  │ │
    # 10 8 23 9 * echo "I love you 💻"

## Code

Dans notre organisation nos tâches régulières seront stockées dans le dossier **src/scheduled-tasks/tasks**.

Les classes se présenterons sous la forme.

```
export class TaskExample {

    static async launch(): void {

    } 
}
```

Et seront appelés dans  **src/scheduled-tasks/index.ts**.

```
import cron from 'node-cron'
import { SpendingSimulatedTask } from './tasks/SpendingSimulated.task'

export function startScheduledTasks() {

    /**
     * Each day at 00:00 am
     */
    cron.schedule("0 0 0 * *", async () => {
        console.log("task 0 0 0 * *");

        /**
         * Simulate Spending
         */
        await SpendingSimulatedTask.launch();
    })
}
```

```
.
`-- src
    |-- BankModels
    |-- database
    |   |-- Connections
    |   `-- services
    |-- scheduled-tasks
    |   |--index.ts
    |   `-- tasks
    |   |   `--__tests__
    |-- tests-utils
    |-- types
    `-- utils
```

### Tests unitaires

Nous pourrons ainsi tester chaque Task indépendament dans le dossier **src/scheduled-tasks/tasks/__tests__**.
