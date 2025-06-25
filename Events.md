### NUI Callbacks (Client to Server)

These events are triggered from the client-side NUI (User Interface) to send data or requests to the server.

| Event Name                          | Description                                                                 | Data Sent (if any)                                       |
| :---------------------------------- | :-------------------------------------------------------------------------- | :------------------------------------------------------- |
| `ts-management:requestEmployeeList` | Requests the server to send the current list of employees.                  | None                                                     |
| `ts-management:depositFunds`        | Requests the server to process a fund deposit.                              | `data.amount` (number)                                   |
| `ts-management:withdrawFunds`       | Requests the server to process a fund withdrawal.                           | `data.amount` (number)                                   |
| `ts-management:sendAnnouncement`    | Sends an announcement message to the server for distribution.               | `data.message` (string)                                  |
| `ts-management:hireEmployee`        | Requests the server to hire a player.                                       | `data.targetPlayerId` (string), `data.initialRank` (string) |
| `ts-management:requestNearbyPlayers`| Requests the server to provide a list of nearby players.                    | None                                                     |
| `ts-management:requestJobRanks`     | Requests the server to provide available job ranks for the boss's job.      | None                                                     |
| `ts-management:requestSocietyFunds` | Requests the server to send the current society balance.                    | None                                                     |
| `ts-management:requestTransactionHistory`| Requests the server to send the transaction history.                      | None                                                     |
| `ts-management:promoteEmployee`     | Requests the server to promote a selected employee.                         | `selectedEmployeeForActions.id` (string)                 |
| `ts-management:demoteEmployee`      | Requests the server to demote a selected employee.                          | `selectedEmployeeForActions.id` (string)                 |
| `ts-management:fireEmployee`        | Requests the server to fire a selected employee.                            | `selectedEmployeeForActions.id` (string)                 |
| `ts-management:closeUI`             | Notifies the server that the UI is being closed, allowing for focus release.| None                                                     |

### Net Events (Server to Client)

These events are triggered from the server-side to send updates or notifications to the client-side NUI.

| Event Name                      | Description                                                  | Data Sent (if any)                                         |
| :------------------------------ | :----------------------------------------------------------- | :--------------------------------------------------------- |
| `ts-management:toggleUI`        | Toggles the visibility of the NUI.                           | `jobName` (string)                                         |
| `ts-management:receiveEmployeeList`| Sends the updated list of employees to the client.          | `employees` (table of employee data)             |
| `ts-management:receiveSocietyFunds`| Sends the current society balance to the client.            | `balance` (number)                               |
| `ts-management:receiveTransactionHistory`| Sends the transaction history to the client.              | `history` (table of transaction data)            |
| `ts-management:receiveNearbyPlayers`| Sends a list of nearby players to the client.               | `players` (table of player data)                 |
| `ts-management:receiveJobRanks` | Sends the available job ranks to the client.                 | `ranks` (table of rank data)                     |
| `ts-management:sendNuiNotification`| Displays a notification message on the client's screen.     | `message` (string), `type` (string: 'success', 'error', 'info') |