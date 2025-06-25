The resource uses two SQL tables to store data.

### `ts_society_funds`

Stores the current balance for each job's society account.
| Column Name | Data Type    | Constraints        | Description                         |
| :---------- | :----------- | :----------------- | :---------------------------------- |
| `job_name`  | `VARCHAR(50)`| `NOT NULL`, `PRIMARY KEY` | The unique name of the job (e.g., 'police', 'ambulance'). |
| `amount`    | `DOUBLE`     | `NOT NULL`, `DEFAULT '0'`| The current money in the society account. |

### `ts_transactions`

Records all transactions related to society funds and employee management.
| Column Name      | Data Type    | Constraints                 | Description                                    |
| :--------------- | :----------- | :-------------------------- | :--------------------------------------------- |
| `id`             | `INT(11)`    | `NOT NULL`, `AUTO_INCREMENT`, `PRIMARY KEY` | Unique identifier for each transaction.      |
| `job_name`       | `VARCHAR(50)`| `NOT NULL`                  | The job name associated with the transaction.  |
| `type`           | `VARCHAR(50)`| `NOT NULL`                  | Type of transaction (e.g., 'deposit', 'withdraw', 'hire', 'promotion', 'demotion', 'fire'). |
| `amount`         | `DOUBLE`     | `NULL DEFAULT NULL`         | The amount of money involved in financial transactions. |
| `initiator_cid`  | `VARCHAR(50)`| `NULL DEFAULT NULL`         | Citizen ID of the player who initiated the action. |
| `initiator_name` | `VARCHAR(100)`| `NULL DEFAULT NULL`         | Name of the player who initiated the action.   |
| `target_cid`     | `VARCHAR(50)`| `NULL DEFAULT NULL`         | Citizen ID of the target player (for employee actions). |
| `target_name`    | `VARCHAR(100)`| `NULL DEFAULT NULL`         | Name of the target player (for employee actions). |
| `reason`         | `TEXT`       | `NULL DEFAULT NULL`         | A brief description or reason for the transaction. |
| `timestamp`      | `BIGINT`     | `NOT NULL`                  | Unix timestamp when the transaction occurred.  |