Welcome to the PharmaConnect360 wiki!

Dummydata for API:
req: /Post
http://{serveraddress}/orders/
{
    "id": 101,
    "clientDetails": {
        "id": 1,
        "name": "PharmaClient Inc.",
        "primaryEmail": "client@example.com",
        "secondaryEmail": "client.secondary@example.com",
        "primaryMobile": "123-456-7890",
        "secondaryMobile": "098-765-4321"
    },
    "orderItems": [
        {
            "id": 1,
            "productName": "API Product 1",
            "quantity": 10,
            "unitPrice": 100.0
        },
        {
            "id": 2,
            "productName": "API Product 2",
            "quantity": 5,
            "unitPrice": 150.0
        }
    ],
    "orderDate": "2024-10-20T12:34:56",
    "status": "PENDING"
}
