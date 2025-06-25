### File Placement

1.  Download the `ts-management` resource.
2.  Place the `ts-management` folder into your FiveM server's `resources` directory (e.g., `txData/resources/[qb]/`).

### Server Configuration

1.  Add `ensure ts-management` to your `server.cfg` file to ensure the resource starts with your server.
    ```
    ensure ts-management
    ```

### Database Setup

The resource automatically creates the necessary database tables (`ts_society_funds` and `ts_transactions`) when the resource starts for the first time. Ensure your `oxmysql` is correctly configured and working.
