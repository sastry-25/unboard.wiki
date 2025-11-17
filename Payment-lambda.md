```
import json
import pymysql
import pymysql.cursors
import os
import datetime

# --- Environment Variables ---
DB_HOST = os.environ["DB_HOST"]
DB_USER = os.environ["DB_USER"]
DB_PASSWORD = os.environ["DB_PASSWORD"]
DB_SCHEMA = os.environ["DB_SCHEMA"]

# --- SQL ---
SQL_INSERT_PAYMENT = """
INSERT INTO PAYMENT (HOLDER_NAME, CARD_NUM, EXP_DATE, CVV, AMOUNT, CREATED_AT)
VALUES (%s, %s, %s, %s, %s, %s)
"""

VALID_PATHS = {"/payment"}


def lambda_handler(event, context):
    try:
        if "requestContext" not in event:
            body = event
            path = "/payment"
            method = "POST"

        else:
            path = (
                event["requestContext"].get("resourcePath")
                or event.get("rawPath", "")
                or ""
            )

            method = (
                event["requestContext"].get("httpMethod")
                or event["requestContext"].get("http", {}).get("method", "")
            )

            if "/" in path:
                path_suffix = "/" + path.split("/")[-1]
            else:
                path_suffix = path

            if method != "POST" or path_suffix not in VALID_PATHS:
                return _response(
                    400,
                    {"error": "Request not recognized", "path": path, "method": method},
                    "POST",
                )

            raw_body = event.get("body")
            try:
                body = json.loads(raw_body) if isinstance(raw_body, str) else raw_body
            except:
                return _response(400, {"error": "Invalid JSON body"}, "POST")

        if not isinstance(body, dict):
            return _response(400, {"error": "Invalid request body"}, "POST")

        required = ["amount", "cardHolder", "cardNumber", "expirationDate", "cvv"]
        if not all(k in body for k in required):
            return _response(
                400,
                {"error": "Missing required payment fields"},
                "POST"
            )

        amount = float(body["amount"])

        conn = pymysql.connect(
            host=DB_HOST,
            user=DB_USER,
            password=DB_PASSWORD,
            db=DB_SCHEMA,
            cursorclass=pymysql.cursors.DictCursor,
            autocommit=True,
        )

        with conn.cursor() as cursor:
            cursor.execute(
                SQL_INSERT_PAYMENT,
                (
                    body["cardHolder"],
                    body["cardNumber"],
                    body["expirationDate"],
                    body["cvv"],
                    amount,
                    datetime.datetime.utcnow(),
                ),
            )
            payment_id = cursor.lastrowid

        payment_token = f"PAY-{payment_id:06d}"

        return _response(
            200,
            {
                "paymentToken": payment_token,
                "status": "APPROVED",
            },
            "POST",
        )

    except Exception as e:
        print(f"ERROR: {e}")
        return _response(
            500,
            {"error": "Internal server error", "message": str(e)},
            "POST"
        )


def _response(status, body_dict, method):
    return {
        "statusCode": status,
        "headers": {
            "Access-Control-Allow-Origin": "*",
            "Access-Control-Allow-Headers": "Content-Type",
            "Access-Control-Allow-Methods": f"{method},OPTIONS",
        },
        "body": json.dumps(body_dict),
    }
```