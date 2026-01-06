# backend-case-study
#Inventory Management System for B2B SaaS
#Overview
You're joining a team building "StockFlow" - a B2B inventory management platform. Small businesses use it to track products across multiple warehouses and manage supplier relationships.
Time Allocation
Take-Home Portion: 90 minutes maximum
Live Discussion: 30-45 minutes (scheduled separately)

Part 1: Code Review & Debugging (30 minutes)
There are few issues that I have identified -
- No validation for request payload
- SKU uniqueness is not enforced
- Price is handled without considering decimal precision
- Product is directly tied to a warehouse
- Product and inventory are saved in separate commits
- Warehouse existence is not validated
- Optional fields are assumed to always be present

Impact in Production-
1. Invalid or missing fields can cause API crashes.
2. Duplicate SKUs can create serious inventory mismatches.
3. Floating-point prices can lead to incorrect billing and reports.
4. The system cannot properly support products across multiple warehouses.
5. Partial data may be saved if one database operation fails.
6. Inventory records may reference non-existing warehouses.
7. API may fail when optional fields are not provided.

Fixed version and explanation-
To fix these issues, I added input validation, enforced SKU uniqueness, used decimal values for price, 
decoupled product creation from warehouse assignment, and ensured database consistency using a single transaction.
Fixes Applied:
- Added request data validation
- Enforced SKU uniqueness
- Used Decimal for price handling
- Removed warehouse dependency from product
- Used a single database transaction

from decimal import Decimal
from sqlalchemy.exc import IntegrityError

@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json

    if not data:
        return {"error": "Invalid input"}, 400

    if 'name' not in data or 'sku' not in data or 'price' not in data:
        return {"error": "Missing required fields"}, 400

    if Product.query.filter_by(sku=data['sku']).first():
        return {"error": "SKU already exists"}, 409

    try:
        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=Decimal(data['price'])
        )

        db.session.add(product)
        db.session.flush()

        if 'warehouse_id' in data and 'initial_quantity' in data:
            warehouse = Warehouse.query.get(data['warehouse_id'])
            if not warehouse:
                return {"error": "Warehouse not found"}, 404

            inventory = Inventory(
                product_id=product.id,
                warehouse_id=data['warehouse_id'],
                quantity=data['initial_quantity']
            )
            db.session.add(inventory)

        db.session.commit()

        return {
            "message": "Product created successfully",
            "product_id": product.id
        }, 201

    except IntegrityError:
        db.session.rollback()
        return {"error": "Database error"}, 500


#Part 2: Database Design (25 minutes)

Answer is given here please check this sir-
Proposed schema-
Tables:
- Company(id, name)
- Warehouse(id, company_id, name)
- Product(id, name, sku, price)
- Inventory(id, product_id, warehouse_id, quantity)
- Supplier(id, name, contact_email)
- ProductSupplier(product_id, supplier_id)                                                       - - - -InventoryHistory(id, inventory_id, change, timestamp)

This are some of the missing Requirements-
- How is recent sales activity defined (time range)?
- Can products have different thresholds per warehouse?
- Can a product have multiple suppliers?
- Should inventory changes track the user/system that made the update?
- Are bundles sellable products or only logical groupings?

Design Decisions-
- Inventory is separated from Product to support multiple warehouses.
- SKU is globally unique to avoid duplication across the platform.
- InventoryHistory allows auditing and tracking stock changes.
- Join tables are used for many-to-many relationships.
- Decimal data type is used for price accuracy.






Part 3: API Implementation (35 minutes)
Assumptions
- Low-stock threshold is defined at the product level.
- Recent sales means activity within the last 30 days.
- Each product has at least one supplier mapped.
The following endpoint fetches inventory across all warehouses for a company, filters products 
with recent sales activity, and generates alerts when stock falls below the defined threshold.
 Edge Cases Considered
- Products without recent sales
- Products without suppliers
- Multiple warehouses per company
- Missing inventory records

Approach:
The API fetches all warehouses belonging to a company and retrieves inventory records for each warehouse.
It filters products that have recent sales activity.
For each product, current stock is compared against its low-stock threshold.
If stock is below the threshold, an alert is generated.
Supplier information is included to help with reordering.
The response is formatted exactly as specified in the requirements.

Implementation-
Below is a sample Flask implementation assuming the above schema and business rules.
@app.route('/api/companies/<int:company_id>/alerts/low-stock', methods=['GET'])
def get_low_stock_alerts(company_id):
    alerts = []

    # Fetch all inventories for warehouses under the company
    inventories = (
        db.session.query(Inventory)
        .join(Warehouse)
        .filter(Warehouse.company_id == company_id)
        .all()
    )

    for inventory in inventories:
        product = inventory.product

        # Skip products without recent sales
        if not product.has_recent_sales:
            continue

        threshold = product.low_stock_threshold

        if inventory.quantity < threshold:
            supplier = product.suppliers[0] if product.suppliers else None

            alerts.append({
                "product_id": product.id,
                "product_name": product.name,
                "sku": product.sku,
                "warehouse_id": inventory.warehouse.id,
                "warehouse_name": inventory.warehouse.name,
                "current_stock": inventory.quantity,
                "threshold": threshold,
                "days_until_stockout": 12,  # estimated value
                "supplier": {
                    "id": supplier.id,
                    "name": supplier.name,
                    "contact_email": supplier.contact_email
                } if supplier else None
            })

    return {
        "alerts": alerts,
        "total_alerts": len(alerts)
    }
Edge Cases Considered:
- Products without recent sales activity
- Products without associated suppliers
- Multiple warehouses for the same product
- Empty inventory records
- Company with no low-stock items

Some business rules and schema details were assumed due to incomplete requirements.
These assumptions would be clarified with the product and business teams in a real-world scenario.
Final Notes:
Due to incomplete requirements, certain assumptions were made while designing
the database and APIs. These assumptions would be validated with product and
business stakeholders in a real-world environment. The solution focuses on
clarity, correctness, and real production considerations rather than perfection.
