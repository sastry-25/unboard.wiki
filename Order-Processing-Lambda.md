Welcome to the unboard wiki!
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