
# Smart Order & Inventory Agent

An Agentic AI system that helps small businesses manage customer orders, check inventory, generate invoices, verify orders, and handle owner approvals.

## Project Overview

The Smart Order & Inventory Agent is developed using Python, LangGraph, Groq AI, Streamlit, and SQLite.

The system allows customers to submit order requests in natural language. The AI understands the request and extracts the required order details. The system then checks inventory, calculates the invoice, verifies the order, and waits for the owner's decision.

Inventory is updated only after the owner approves an order.

## Main Features

- Natural-language order understanding using Groq AI.
- Automatic extraction of customer name, product name, and quantity.
- Inventory and stock availability checking.
- Automatic invoice calculation in PKR.
- Pending order creation.
- Order verification against database records.
- Owner approval and rejection.
- Automatic inventory update after approval.
- No stock deduction for rejected orders.
- Recent order history.
- Streamlit-based user interface.

## Specialized Agents

### 1. Request & Planning Agent

- Understands customer requests using Groq AI.
- Extracts customer name, product name, and quantity.
- Validates the extracted information.
- Prepares a task plan for order processing.

### 2. Inventory & Order Agent

- Checks product availability.
- Calculates the invoice.
- Creates a pending order.
- Uses Python tools to interact with the inventory database.

### 3. Verification Agent

- Checks stock availability.
- Verifies invoice calculations.
- Checks order creation.
- Verifies the actual order record in the database.

## Order Approval Process

The workflow is managed through LangGraph.

1. Customer submits a natural-language order request.
2. Request & Planning Agent extracts and validates the order details.
3. Inventory & Order Agent checks stock and calculates the invoice.
4. A pending order is created.
5. Verification Agent checks the order information.
6. The workflow pauses and waits for owner approval.
7. If approved, the order status becomes APPROVED and inventory is updated.
8. If rejected, the order status becomes REJECTED and inventory remains unchanged.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Groq API | Natural-language understanding |
| GPT-OSS-120B | AI model |
| LangGraph | Agent workflow orchestration |
| Streamlit | Web-based user interface |
| SQLite | Database management |
| Python-dotenv | Environment variable management |
| Pytest | Automated testing |

## Project Structure

```text
Smart_Order_Inventory_Agent/
│
├── agents/
│   ├── request_planner.py
│   ├── inventory_order.py
│   └── verification.py
│
├── app/
│   └── main.py
│
├── data/
│   └── business.db
│
├── database/
│   └── db.py
│
├── graph/
│   ├── state.py
│   └── workflow.py
│
├── tests/
│   ├── conftest.py
│   ├── test_inventory.py
│   ├── test_invoice.py
│   ├── test_order_tools.py
│   ├── test_workflow.py
│   ├── manual_llm_workflow.py
│   └── manual_llm_approval.py
│
├── tools/
│   ├── inventory_tools.py
│   ├── invoice_tools.py
│   ├── order_tools.py
│   └── llm_client.py
│
├── screenshots/
│
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Installation and Setup

### 1. Clone or download the project

Open the project folder in VS Code.

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure the environment variables

Create a `.env` file in the main project folder.

Add your Groq API key and model:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b
```

A Groq API key is required for natural-language order processing.

### 5. Initialize the database

```bash
python -m database.db
```

This creates the required SQLite tables and inserts the sample products. Existing products are not duplicated.

### 6. Run the application

```bash
streamlit run app/main.py
```

Open the local URL displayed in the terminal, usually:

```text
http://localhost:8501
```

## Sample Products

The initial sample inventory includes:

| Product | Unit Price |
|---|---:|
| Black Shirt | Rs. 1,500 |
| White Shirt | Rs. 1,200 |
| Denim Jeans | Rs. 2,500 |

## Example Customer Request

```text
Ali wants to order 2 Black Shirts.
```

The AI extracts:

- Customer Name: Ali
- Product Name: Black Shirt
- Quantity: 2

The system checks stock, generates the invoice, verifies the order, and waits for owner approval.

## Testing

Run the automated test suite:

```bash
python -m pytest tests/ -v
```

The current automated test suite contains 24 tests covering:

- Inventory checking
- Invalid product and quantity handling
- Invoice calculations
- Order creation
- Order approval and rejection
- Duplicate approval and rejection prevention
- LangGraph approval and rejection workflows

The automated tests use a temporary database to avoid modifying the original business database.

### Manual AI Workflow Tests

Test the natural-language rejection workflow:

```bash
python -m tests.manual_llm_workflow
```

Test the natural-language approval workflow:

```bash
python -m tests.manual_llm_approval
```

These manual tests require a working Groq API key and use temporary databases.

## Important Business Rule

**Inventory is deducted only after owner approval.**

Rejected orders do not change product stock.

## Security

- Keep the actual `.env` file private.
- Never share or upload API keys.
- Use `.env.example` as a configuration template.
- Local database files are excluded from Git.

## Current Development Status

Implemented:

- Three specialized agent modules.
- Groq-based natural-language extraction.
- LangGraph workflow.
- SQLite database and inventory tools.
- Invoice and order management.
- Owner approval and rejection.
- Verification mechanism.
- Streamlit application.
- Recent order history.
- 24 passing automated tests.

