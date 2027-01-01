Orders REST API

A RESTful API for managing customer orders, built with Python, Django, and Django REST Framework.


Order Model
Field	Description
id	Unique order identifier
customer_name	Customer name
product_name	Product name
quantity	Order quantity
unit_price	Product unit price
status	Order status
created_at	Creation timestamp
updated_at	Last update timestamp


API Endpoints
Method	Endpoint	Description
GET	/api/orders/	Get all orders
GET	/api/orders/{id}/	Get order by ID
POST	/api/orders/	Create an order
PUT	/api/orders/{id}/	Replace an order
PATCH	/api/orders/{id}/	Partially update an order
DELETE	/api/orders/{id}/	Delete an order
Installation

Clone the repository:

bash
git clone https://github.com/YOUR_USERNAME/orders-rest-api.git
cd orders-rest-api


Create a virtual environment:

bash
python -m venv venv


Activate the environment:


venv\Scripts\activate




Install dependencies:

pip install -r requirements.txt


Run migrations:

python manage.py migrate


Start the development server:

python manage.py runserver


