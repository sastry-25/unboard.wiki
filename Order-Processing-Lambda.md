```
import json
import urllib.request
import random

API_URL = "https://------.execute-api.us-east-2.amazonaws.com/dev/inventory-management/inventory/items/"

def lambda_handler(event, context):
    order_info = {}
    
    # Parse request body
    try:
        body = json.loads(event['body'])
    except Exception as e:
        return {
            'statusCode': 400,
            'headers': {
                'Access-Control-Allow-Origin': '*',
                'Access-Control-Allow-Headers': 'Content-Type',
                'Access-Control-Allow-Methods': 'POST,OPTIONS'
            },
            'body': json.dumps({'message': 'Invalid request body'})
        }
    
    # Validate required fields exist
    if 'items' not in body or 'shipping' not in body or 'payment' not in body:
        return {
            'statusCode': 400,
            'headers': {
                'Access-Control-Allow-Origin': '*',
                'Access-Control-Allow-Headers': 'Content-Type',
                'Access-Control-Allow-Methods': 'POST,OPTIONS'
            },
            'body': json.dumps({'message': 'Missing required fields: items, shipping, or payment'})
        }
    
    # Process order items - check inventory availability
    try:
        order_info['items'] = []
        for item in body['items']:
            r = urllib.request.urlopen(urllib.request.Request(
                url=API_URL + str(item['id']),
                method='GET'
            ))
            data = json.loads(r.read())
            
            # Check if sufficient quantity available
            if data['quantity'] < item['quantity']:
                return {
                    'statusCode': 400,
                    'headers': {
                        'Access-Control-Allow-Origin': '*',
                        'Access-Control-Allow-Headers': 'Content-Type',
                        'Access-Control-Allow-Methods': 'POST,OPTIONS'
                    },
                    'body': json.dumps({
                        'message': 'Item ' + str(item['id']) + ' not in stock',
                        'availableQuantity': data['quantity']
                    })
                }
            
            # Add item details to order
            order_info['items'].append({
                'id': item['id'],
                'name': data.get('name', 'Unknown'),
                'quantity': item['quantity'],
                'price': data.get('price', 0)
            })
            
    except urllib.error.HTTPError as e:
        return {
            'statusCode': 404,
            'headers': {
                'Access-Control-Allow-Origin': '*',
                'Access-Control-Allow-Headers': 'Content-Type',
                'Access-Control-Allow-Methods': 'POST,OPTIONS'
            },
            'body': json.dumps({'message': 'Item not found'})
        }
    except Exception as e:
        print(e)
        return {
            'statusCode': 500,
            'headers': {
                'Access-Control-Allow-Origin': '*',
                'Access-Control-Allow-Headers': 'Content-Type',
                'Access-Control-Allow-Methods': 'POST,OPTIONS'
            },
            'body': json.dumps({'message': 'Error processing order items'})
        }
    
    # Process order shipping
    try:
        order_info['shipping'] = {
            'name': body['shipping']['name'],
            'address': body['shipping']['address'],
            'city': body['shipping']['city'],
            'state': body['shipping']['state'],
            'zip': body['shipping']['zip']
        }
    except KeyError as e:
        return {
            'statusCode': 400,
            'headers': {
                'Access-Control-Allow-Origin': '*',
                'Access-Control-Allow-Headers': 'Content-Type',
                'Access-Control-Allow-Methods': 'POST,OPTIONS'
            },
            'body': json.dumps({'message': f'Missing shipping field: {str(e)}'})
        }
    
    # Process order payment
    try:
        order_info['payment'] = {
            'cardNumber': '****' + body['payment']['cardNumber'][-4:],  # Only last 4 digits
            'cardHolder': body['payment']['cardHolder'],
            'expirationDate': body['payment']['expirationDate']
        }
    except KeyError as e:
        return {
            'statusCode': 400,
            'headers': {
                'Access-Control-Allow-Origin': '*',
                'Access-Control-Allow-Headers': 'Content-Type',
                'Access-Control-Allow-Methods': 'POST,OPTIONS'
            },
            'body': json.dumps({'message': f'Missing payment field: {str(e)}'})
        }
    
    # Generate confirmation number
    confirmation_number = f"ORD-{random.randint(100000, 999999)}"
    
    # Calculate order total
    total = sum(item['quantity'] * item['price'] for item in order_info['items'])
    
    # Return success response
    return {
        'statusCode': 200,
        'headers': {
            'Access-Control-Allow-Origin': '*',
            'Access-Control-Allow-Headers': 'Content-Type',
            'Access-Control-Allow-Methods': 'POST,OPTIONS'
        },
        'body': json.dumps({
            'confirmationNumber': confirmation_number,
            'message': 'Order processed successfully',
            'orderTotal': round(total, 2),
            'orderDetails': order_info
        })
    }
```

DB implementation

```
import json
import urllib.request
import urllib.error
import random
import pymysql
import pymysql.cursors
import os
import datetime

DB_HOST = os.environ["DB_HOST"]
DB_USER = os.environ["DB_USER"]
DB_PASSWORD = os.environ["DB_PASSWORD"]
DB_SCHEMA = os.environ["DB_SCHEMA"]
INVENTORY_API_BASE = os.environ.get("INVENTORY_API_BASE", "")

SQL_INSERT_SHIPPING = """
INSERT INTO SHIPPING_INFO (ADDRESS1, ADDRESS2, CITY, STATE, COUNTRY, POSTAL_CODE, EMAIL)
VALUES (%s, %s, %s, %s, %s, %s, %s)
"""

SQL_INSERT_PAYMENT = """
INSERT INTO PAYMENT_INFO (HOLDER_NAME, CARD_NUM, EXP_DATE, CVV)
VALUES (%s, %s, %s, %s)
"""

SQL_INSERT_ORDER = """
INSERT INTO CUSTOMER_ORDER (CUSTOMER_NAME, CUSTOMER_EMAIL, SHIPPING_INFO_ID_FK, PAYMENT_INFO_ID_FK, STATUS)
VALUES (%s, %s, %s, %s, 'New')
"""

SQL_INSERT_LINE_ITEM = """
INSERT INTO CUSTOMER_ORDER_LINE_ITEM (ITEM_NUMBER, ITEM_NAME, QUANTITY, CUSTOMER_ORDER_ID_FK)
VALUES (%s, %s, %s, %s)
"""

SQL_UPDATE_STOCK = """
UPDATE ITEM
SET AVAILABLE_QUANTITY = AVAILABLE_QUANTITY - %s
WHERE ITEM_NUMBER = %s
"""

PATH_ORDER = "/order-processing/order"

def lambda_handler(event, context):
    print("=== LAMBDA START ===")
    print("TIME:", datetime.datetime.utcnow().isoformat())
    print("RAW EVENT:", json.dumps(event)[:800])

    if isinstance(event, dict) and "requestContext" in event:
        # API Gateway (REST or HTTP)
        path = event.get("requestContext", {}).get("resourcePath") or event.get("rawPath", "")
        method = (
            event.get("requestContext", {}).get("httpMethod")
            or event.get("requestContext", {}).get("http", {}).get("method", "")
        )
        body_raw = event.get("body")
        try:
            body = json.loads(body_raw) if isinstance(body_raw, str) else body_raw
        except Exception:
            body = {}
    else:
        print("INFO: Direct JSON event detected — using default path/method")
        path = PATH_ORDER
        method = "POST"
        body = event

    print("PATH VALUE:", path)
    print("METHOD VALUE:", method)

    if path != PATH_ORDER or method != "POST":
        print("Invalid path/method. Falling back.")
        return _response(400, {"error": "Request not recognized", "path": path, "method": method}, "POST")

    if not isinstance(body, dict):
        return _response(400, {"message": "Invalid request body"}, "POST")

    required = ["items", "shipping", "payment"]
    if not all(k in body for k in required):
        return _response(400, {"message": "Missing required fields: items, shipping, or payment"}, "POST")

    order_items = body["items"]
    shipping = body["shipping"]
    payment = body["payment"]

    conn = None
    try:
        print("STEP: Connecting to DB...")
        conn = pymysql.connect(
            host=DB_HOST,
            user=DB_USER,
            password=DB_PASSWORD,
            db=DB_SCHEMA,
            cursorclass=pymysql.cursors.DictCursor,
            autocommit=False
        )

        validated_items = []
        total = 0.0

        print("STEP: Validating inventory...")
        for item in order_items:
            try:
                url = f"{INVENTORY_API_BASE}/inventory-management/inventory/items/{item['id']}"
                r = urllib.request.urlopen(urllib.request.Request(url=url, method="GET"))
                data = json.loads(r.read())

                insufficient_stock = []

                for item in order_items:
                    try:
                        r = urllib.request.urlopen(
                            urllib.request.Request(url=API_URL + str(item["id"]), method="GET")
                        )
                        data = json.loads(r.read())

                        if data["AVAILABLE_QUANTITY"] < item["quantity"]:
                            insufficient_stock.append({
                                "itemId": item["id"],
                                "itemName": data["NAME"],
                                "requested": item["quantity"],
                                "available": data["AVAILABLE_QUANTITY"]
                            })
                        else:
                            validated_items.append({
                                "ITEM_NUMBER": data["ITEM_NUMBER"],
                                "ITEM_NAME": data["NAME"],
                                "QUANTITY": item["quantity"],
                                "PRICE": data["UNIT_PRICE"]
                            })
                            total += item["quantity"] * data["UNIT_PRICE"]

                    except urllib.error.HTTPError:
                        return _response(404, {"message": f"Item {item['id']} not found"}, "POST")
                    except Exception as e:
                        print(f"Inventory lookup failed: {e}")
                        return _response(500, {"message": "Error checking inventory"}, "POST")

                if insufficient_stock:
                    return _response(
                        400,
                        {
                            "message": "Insufficient stock to fulfill your order.",
                            "items": insufficient_stock
                        },
                        "POST"
                    )


                validated_items.append({
                    "ITEM_NUMBER": data["ITEM_NUMBER"],
                    "ITEM_NAME": data["NAME"],
                    "QUANTITY": item["quantity"],
                    "PRICE": data["UNIT_PRICE"]
                })
                total += item["quantity"] * data["UNIT_PRICE"]

            except urllib.error.HTTPError:
                return _response(404, {"message": f"Item {item['id']} not found"}, "POST")
            except Exception as e:
                print("Inventory check failed:", str(e))
                return _response(500, {"message": "Error checking inventory", "error": str(e)}, "POST")

        with conn.cursor() as cursor:
            print("STEP: Inserting shipping info...")
            cursor.execute(
                SQL_INSERT_SHIPPING,
                (
                    shipping.get("address1", ""),
                    shipping.get("address2", ""),
                    shipping.get("city", ""),
                    shipping.get("state", ""),
                    shipping.get("country", ""),
                    shipping.get("postalCode", ""),
                    shipping.get("email", "")
                )
            )
            shipping_id = cursor.lastrowid

        with conn.cursor() as cursor:
            print("STEP: Inserting payment info...")
            cursor.execute(
                SQL_INSERT_PAYMENT,
                (
                    payment.get("cardHolder", ""),
                    payment.get("cardNumber", ""),
                    payment.get("expirationDate", ""),
                    payment.get("cvv", "")
                )
            )
            payment_id = cursor.lastrowid

        with conn.cursor() as cursor:
            print("STEP: Inserting order record...")
            cursor.execute(
                SQL_INSERT_ORDER,
                (
                    body.get("customerName", "Guest"),
                    body.get("customerEmail", shipping.get("email", "")),
                    shipping_id,
                    payment_id
                )
            )
            order_id = cursor.lastrowid

        with conn.cursor() as cursor:
            print("STEP: Inserting order line items...")
            for item in validated_items:
                cursor.execute(
                    SQL_INSERT_LINE_ITEM,
                    (item["ITEM_NUMBER"], item["ITEM_NAME"], item["QUANTITY"], order_id)
                )
                cursor.execute(SQL_UPDATE_STOCK, (item["QUANTITY"], item["ITEM_NUMBER"]))

        print("STEP: Commit transaction...")
        conn.commit()

        confirmation_number = f"ORD-{order_id:06d}"
        print("ORDER SUCCESS:", confirmation_number)

        return _response(
            200,
            {
                "confirmationNumber": confirmation_number,
                "message": "Order processed successfully",
                "orderTotal": round(total, 2),
                "orderId": order_id,
                "shippingId": shipping_id,
                "paymentId": payment_id
            },
            "POST"
        )

    except Exception as e:
        if conn:
            conn.rollback()
        print("ERROR:", str(e))
        return _response(500, {"error": "Internal server error", "message": str(e)}, "POST")

    finally:
        if conn and conn.open:
            conn.close()


def _response(status, body_dict, method):
    return {
        "statusCode": status,
        "headers": {
            "Access-Control-Allow-Origin": "*",
            "Access-Control-Allow-Headers": "Content-Type",
            "Access-Control-Allow-Methods": f"{method},OPTIONS"
        },
        "body": json.dumps(body_dict)
    }
```