# Django CRUD Project

A simple Django application demonstrating CRUD (Create, Read, Update, Delete) operations with templates.

## Features

- **Create**: Add new products with name, description, price, and quantity
- **Read**: View all products in a list or view individual product details
- **Update**: Edit existing product information
- **Delete**: Remove products from the database
- **Bootstrap UI**: Responsive and user-friendly interface
- **Django Admin**: Full admin interface for managing products

## Project Structure

```
CRUD/
├── crud_project/          # Main project settings
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── products/              # App for CRUD operations
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   ├── admin.py
│   └── apps.py
├── templates/             # HTML templates
│   ├── base.html
│   └── products/
│       ├── product_list.html
│       ├── product_detail.html
│       ├── product_form.html
│       └── product_confirm_delete.html
├── manage.py
└── requirements.txt
```

## Installation & Setup

1. **Install Python** (Python 3.8+)

2. **Create a virtual environment** (optional but recommended):
   ```bash
   python -m venv venv
   venv\Scripts\activate  # On Windows
   source venv/bin/activate  # On macOS/Linux
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Run migrations**:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Create a superuser** (for Django admin):
   ```bash
   python manage.py createsuperuser
   ```

6. **Run the development server**:
   ```bash
   python manage.py runserver
   ```

7. **Access the application**:
   - Main app: http://127.0.0.1:8000/
   - Admin panel: http://127.0.0.1:8000/admin/

## Usage

### Product Management

- **View Products**: Navigate to the home page to see all products
- **Add Product**: Click "Add Product" or use the button in the navigation
- **View Details**: Click "View" on any product to see detailed information
- **Edit Product**: Click "Edit" to modify product information
- **Delete Product**: Click "Delete" and confirm to remove a product

## Models

### Product Model

```python
- name: CharField (max 200 characters)
- description: TextField (optional)
- price: DecimalField (up to 10 digits, 2 decimals)
- quantity: IntegerField (default: 0)
- created_at: DateTimeField (auto-set on creation)
- updated_at: DateTimeField (auto-update on change)
```

## URLs

| URL | View | Action |
|-----|------|--------|
| `/` | product_list | List all products |
| `/create/` | product_create | Create new product |
| `/product/<id>/` | product_detail | View product details |
| `/product/<id>/edit/` | product_update | Edit product |
| `/product/<id>/delete/` | product_delete | Delete product |
| `/admin/` | Django Admin | Manage via admin panel |

## Technologies Used

- **Django 4.2**: Web framework
- **SQLite**: Database (default)
- **Bootstrap 5**: CSS framework for responsive design
- **Python 3**: Programming language

## Notes

- The project uses SQLite by default, which is suitable for development
- For production, consider using PostgreSQL or MySQL
- The SECRET_KEY in settings.py should be changed for production
- DEBUG is set to True for development; change to False for production

## License

This project is open source and available under the MIT License.
