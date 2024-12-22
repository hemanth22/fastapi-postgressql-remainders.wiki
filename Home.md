Welcome to the fastapi-postgressql-remainders wiki!

## Test script to verify whether fastapi is working or not

```shell
curl -X POST "http://127.0.0.1:8000/add_reminder/" \
-H "Content-Type: application/json" \
-d '{
    "message_date": "20-12-2024",
    "message": "Remainder to follow up TWS Activity"
}'
```