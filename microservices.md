Okay, let's break down the migration of your monolithic Bookstore application into microservices and its subsequent deployment to EC2 on AWS.  I'll provide a step-by-step guide, aiming to keep the code within the same repository for ease of management.  This process is iterative and requires careful planning and testing.

**High-Level Strategy:**

1.  **Code Analysis & Decomposition:** Understand the existing codebase and identify clear boundaries for the microservices.
2.  **Database Strategy:** Plan how data will be divided (or shared) between microservices.
3.  **API Design:** Define the API contracts between the microservices.
4.  **Microservice Implementation:** Extract and refactor code into individual microservice repositories/directories.
5.  **Deployment Pipeline:** Set up infrastructure (EC2 instances, load balancers, etc.) and a deployment pipeline.

**Step-by-Step Guide**

**Phase 1: Code Analysis and Planning**

1.  **Project Setup & Version Control (If not already done):**
    *   Make sure you have Git installed.
    *   Initialize a Git repository: `git init` in your `BookStore-Telematic` directory.
    *   Create a `.gitignore` file to exclude unnecessary files (e.g., `.DS_Store`, `__pycache__`).

2.  **Understand the Existing Code:**
    *   Carefully review the `app.py`, `controllers`, `models`, and `templates` directories.
    *   Identify the dependencies of each module.
    *   Understand the flow of data between different parts of the application.

3.  **Define Microservice Boundaries (Based on the Project Description):**

    *   **Authentication Service:** Responsible for user registration, login, logout.  Will manage the `user` model and `auth_controller.py`.
    *   **Catalog Service:**  Handles the display and management of books.  Will manage the `book` model and `book_controller.py`.
    *   **Purchase Service:** Deals with purchases, payments, and delivery. Will manage the models `delivery_assignment.py`,`delivery.py`, `payment.py`, `purchase.py`, `delivery_controller.py`, `payment_controller.py`, `purchase_controller.py`

4.  **Database Strategy:**

    *   **Option 1 (Database per service):** Each microservice has its own database.  This is generally the recommended approach for loose coupling.  Requires data migration and duplication in some cases (e.g. user data between services).
    *   **Option 2 (Shared Database):** All microservices share the same database.  Simpler to implement initially, but can lead to tight coupling and performance issues.  If you choose this, use separate schemas for each service.

    For this example, I'll use **Option 1 (Database per service):** This means you'll need to create separate databases (e.g., `auth_db`, `catalog_db`, `purchase_db`).

5.  **API Design:**
    *   Define the APIs that each microservice will expose.  Use RESTful principles.  Here's a basic example:

        *   **Authentication Service:**
            *   `/auth/register` (POST): Register a new user.
            *   `/auth/login` (POST): Log in a user.
            *   `/auth/logout` (POST): Log out a user.
            *   `/auth/user/{user_id}` (GET): Get user information.
        *   **Catalog Service:**
            *   `/catalog/books` (GET): List all books.
            *   `/catalog/books/{book_id}` (GET): Get a specific book.
            *   `/catalog/books` (POST): Add a new book (admin only).
            *   `/catalog/books/{book_id}` (PUT): Update a book (admin only).
            *   `/catalog/books/{book_id}` (DELETE): Delete a book (admin only).
        *   **Purchase Service:**
            *   `/purchase/purchases` (POST): Create a new purchase.
            *   `/purchase/purchases/{purchase_id}` (GET): Get a specific purchase.
            *   `/purchase/payments` (POST): Create a payment.
            *   `/purchase/deliveries` (POST): Create a delivery.

    *   Use JSON for data exchange.
    *   Implement authentication and authorization for each API endpoint.

**Phase 2: Microservice Implementation**

1.  **Create Microservice Directories:**

    ```bash
    mkdir microservices
    mkdir microservices/auth_service
    mkdir microservices/catalog_service
    mkdir microservices/purchase_service
    ```

2.  **Move Code to Microservice Directories and Refactor:**

    *   **Authentication Service (`microservices/auth_service`):**
        *   Move `models/user.py` to `microservices/auth_service/models.py`.
        *   Move `controllers/auth_controller.py` to `microservices/auth_service/controllers.py`.
        *   Create a new `app.py` in `microservices/auth_service`:

            ```python
            # microservices/auth_service/app.py
            from flask import Flask
            from flask_sqlalchemy import SQLAlchemy
            from controllers import auth_controller
            from config import Config

            app = Flask(__name__)
            app.config.from_object(Config)  # Load database configuration
            db = SQLAlchemy(app)

            #Import models
            from models import models

            app.register_blueprint(auth_controller.bp)

            if __name__ == '__main__':
                with app.app_context():
                    db.create_all()
                app.run(debug=True, host='0.0.0.0')
            ```
        * Create the models.py in the microservices, with all the models
                ```python
                    from flask_sqlalchemy import SQLAlchemy
                    db = SQLAlchemy()

                    class User(db.Model):
                        id = db.Column(db.Integer, primary_key=True)
                        username = db.Column(db.String(80), unique=True, nullable=False)
                        password = db.Column(db.String(120), nullable=False)

                        def __repr__(self):
                            return f'<User {self.username}>'
                ```
        * Create a `requirements.txt` file:

            ```
            Flask
            Flask-SQLAlchemy
            Werkzeug
            python-dotenv
            bcrypt
            ```

        * Create `config.py`:
            ```python
            import os
            from dotenv import load_dotenv

            load_dotenv()

            class Config:
                SECRET_KEY = os.environ.get('SECRET_KEY') or 'your_secret_key'
                SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL') or 'mysql://user:password@localhost/auth_db'  # Replace with your database URL
                SQLALCHEMY_TRACK_MODIFICATIONS = False
            ```
        *   Update `controllers.py` to use the new database and API structure:

            ```python
            # microservices/auth_service/controllers.py
            from flask import Blueprint, request, jsonify
            from models import User
            from extensions import db
            from werkzeug.security import generate_password_hash, check_password_hash
            import bcrypt

            bp = Blueprint('auth', __name__, url_prefix='/auth')

            @bp.route('/register', methods=['POST'])
            def register():
                data = request.get_json()
                username = data.get('username')
                password = data.get('password')

                if not username or not password:
                    return jsonify({'message': 'Username and password are required'}), 400

                existing_user = User.query.filter_by(username=username).first()
                if existing_user:
                    return jsonify({'message': 'Username already exists'}), 400

                hashed_password = bcrypt.hashpw(password.encode('utf-8'), bcrypt.gensalt())
                new_user = User(username=username, password=hashed_password.decode('utf-8'))
                db.session.add(new_user)
                db.session.commit()

                return jsonify({'message': 'User created successfully'}), 201


            @bp.route('/login', methods=['POST'])
            def login():
                data = request.get_json()
                username = data.get('username')
                password = data.get('password')

                if not username or not password:
                    return jsonify({'message': 'Username and password are required'}), 400

                user = User.query.filter_by(username=username).first()
                if not user or not bcrypt.checkpw(password.encode('utf-8'), user.password.encode('utf-8')):
                    return jsonify({'message': 'Invalid username or password'}), 401

                # TODO: Generate a JWT token here for authentication
                # Example using Flask and JWT:
                # import jwt
                # token = jwt.encode({'user_id': user.id, 'exp': datetime.datetime.utcnow() + datetime.timedelta(hours=1)}, app.config['SECRET_KEY'])
                # return jsonify({'token': token.decode('UTF-8')}), 200
                return jsonify({'message': 'Logged in successfully'}), 200

            @bp.route('/logout', methods=['POST'])
            def logout():
                # TODO: Implement token revocation or blacklisting if using JWT
                return jsonify({'message': 'Logged out successfully'}), 200

            ```

    *   **Catalog Service (`microservices/catalog_service`):**
        *   Move `models/book.py` to `microservices/catalog_service/models.py`.
        *   Move `controllers/book_controller.py` to `microservices/catalog_service/controllers.py`.
        *   Create a new `app.py` in `microservices/catalog_service`:

            ```python
            # microservices/catalog_service/app.py
            from flask import Flask
            from flask_sqlalchemy import SQLAlchemy
            from controllers import book_controller
            from config import Config

            app = Flask(__name__)
            app.config.from_object(Config)  # Load database configuration
            db = SQLAlchemy(app)

            #Import models
            from models import models

            app.register_blueprint(book_controller.bp)


            if __name__ == '__main__':
                with app.app_context():
                    db.create_all()
                app.run(debug=True, host='0.0.0.0')
            ```

                * Create the models.py in the microservices, with all the models
                    ```python
                        from flask_sqlalchemy import SQLAlchemy
                        db = SQLAlchemy()

                        class Book(db.Model):
                            id = db.Column(db.Integer, primary_key=True)
                            title = db.Column(db.String(200), nullable=False)
                            author = db.Column(db.String(100), nullable=False)
                            price = db.Column(db.Float, nullable=False)
                            # Add other fields as needed

                            def __repr__(self):
                                return f'<Book {self.title}>'
                    ```

        * Create a `requirements.txt` file:

            ```
            Flask
            Flask-SQLAlchemy
            Werkzeug
            python-dotenv
            ```
        * Create `config.py`:
            ```python
            import os
            from dotenv import load_dotenv

            load_dotenv()

            class Config:
                SECRET_KEY = os.environ.get('SECRET_KEY') or 'your_secret_key'
                SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL') or 'mysql://user:password@localhost/catalog_db'  # Replace with your database URL
                SQLALCHEMY_TRACK_MODIFICATIONS = False
            ```

    *   **Purchase Service (`microservices/purchase_service`):**
        *   Move `models/delivery_assignment.py`, `models/delivery.py`, `models/payment.py`, `models/purchase.py` to `microservices/purchase_service/models.py`.
        *   Move `controllers/delivery_controller.py`, `controllers/payment_controller.py`, `controllers/purchase_controller.py` to `microservices/purchase_service/controllers.py`.
        *   Create a new `app.py` in `microservices/purchase_service`:

            ```python
            # microservices/purchase_service/app.py
            from flask import Flask
            from flask_sqlalchemy import SQLAlchemy
            from controllers import delivery_controller, payment_controller, purchase_controller
            from config import Config

            app = Flask(__name__)
            app.config.from_object(Config)  # Load database configuration
            db = SQLAlchemy(app)

            #Import models
            from models import models

            app.register_blueprint(delivery_controller.bp)
            app.register_blueprint(payment_controller.bp)
            app.register_blueprint(purchase_controller.bp)


            if __name__ == '__main__':
                with app.app_context():
                    db.create_all()
                app.run(debug=True, host='0.0.0.0')
            ```
               * Create the models.py in the microservices, with all the models
                    ```python
                        from flask_sqlalchemy import SQLAlchemy
                        db = SQLAlchemy()

                        class Purchase(db.Model):
                            id = db.Column(db.Integer, primary_key=True)
                            book_id = db.Column(db.Integer, nullable=False)
                            user_id = db.Column(db.Integer, nullable=False)
                            quantity = db.Column(db.Integer, nullable=False)
                            # Add other fields as needed

                            def __repr__(self):
                                return f'<Purchase {self.id}>'

                        class Payment(db.Model):
                            id = db.Column(db.Integer, primary_key=True)
                            purchase_id = db.Column(db.Integer, nullable=False)
                            amount = db.Column(db.Float, nullable=False)
                            # Add other fields as needed

                            def __repr__(self):
                                return f'<Payment {self.id}>'

                        class Delivery(db.Model):
                            id = db.Column(db.Integer, primary_key=True)
                            purchase_id = db.Column(db.Integer, nullable=False)
                            address = db.Column(db.String(200), nullable=False)
                            # Add other fields as needed

                            def __repr__(self):
                                return f'<Delivery {self.id}>'

                        class DeliveryAssignment(db.Model):
                            id = db.Column(db.Integer, primary_key=True)
                            delivery_id = db.Column(db.Integer, nullable=False)
                            courier = db.Column(db.String(100), nullable=False)

                            def __repr__(self):
                                return f'<DeliveryAssignment {self.id}>'
                    ```

        * Create a `requirements.txt` file:

            ```
            Flask
            Flask-SQLAlchemy
            Werkzeug
            python-dotenv
            ```
        * Create `config.py`:
            ```python
            import os
            from dotenv import load_dotenv

            load_dotenv()

            class Config:
                SECRET_KEY = os.environ.get('SECRET_KEY') or 'your_secret_key'
                SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL') or 'mysql://user:password@localhost/purchase_db'  # Replace with your database URL
                SQLALCHEMY_TRACK_MODIFICATIONS = False
            ```

    *   **Update Dockerfile:**

        Update the Dockerfile to include the services. This is an example, change the port for everyone.
        ```dockerfile
        FROM python:3.9-slim-buster

        WORKDIR /app

        COPY requirements.txt .
        RUN pip install --no-cache-dir -r requirements.txt

        COPY microservices/auth_service .
        
        EXPOSE 5000

        CMD ["python", "app.py"]
        ```
        *   **Update docker-compose.yml:**

        You need to update the docker-compose.yml to include the new services
        ```yml
        version: "3.8"
        services:
          auth_service:
            build:
              context: .
              dockerfile: Dockerfile-auth
            ports:
              - "5000:5000"
            environment:
              DATABASE_URL: mysql://user:password@db/auth_db
            depends_on:
              - db

          catalog_service:
            build:
              context: .
              dockerfile: Dockerfile-catalog
            ports:
              - "5001:5000"
            environment:
              DATABASE_URL: mysql://user:password@db/catalog_db
            depends_on:
              - db

          purchase_service:
            build:
              context: .
              dockerfile: Dockerfile-purchase
            ports:
              - "5002:5000"
            environment:
              DATABASE_URL: mysql://user:password@db/purchase_db
            depends_on:
              - db

          db:
            image: mysql:8.0
            environment:
              MYSQL_ROOT_PASSWORD: root
              MYSQL_USER: user
              MYSQL_PASSWORD: password
              MYSQL_DATABASE: auth_db # You can create a script to init the database and create more dbs

            ports:
              - "3306:3306"
            volumes:
              - db_data:/var/lib/mysql

        volumes:
          db_data:
        ```

3.  **Inter-Service Communication:**

    *   Use HTTP requests (e.g., `requests` library in Python) to communicate between the microservices.
    *   For example, when a user creates a purchase, the Purchase Service might need to call the Catalog Service to verify the book exists and update the stock.

4.  **Update the Main app.py:**

To centralize the entrypoint, the `app.py` should be modified to act as a reverse proxy to redirect to the correct service.
```python
from flask import Flask, request, redirect

app = Flask(__name__)

# Define routes to proxy requests to microservices
@app.route('/auth/<path:path>', methods=['GET', 'POST', 'PUT', 'DELETE'])
def auth_proxy(path):
    auth_service_url = 'http://localhost:5000'  # Replace with your auth service URL
    return proxy_request(auth_service_url, path)

@app.route('/catalog/<path:path>', methods=['GET', 'POST', 'PUT', 'DELETE'])
def catalog_proxy(path):
    catalog_service_url = 'http://localhost:5001'  # Replace with your catalog service URL
    return proxy_request(catalog_service_url, path)

@app.route('/purchase/<path:path>', methods=['GET', 'POST', 'PUT', 'DELETE'])
def purchase_proxy(path):
    purchase_service_url = 'http://localhost:5002'  # Replace with your purchase service URL
    return proxy_request(purchase_service_url, path)

def proxy_request(service_url, path):
    target_url = f"{service_url}/{path}"
    # Here you would use the `requests` library to forward the request
    # and handle the response from the microservice
    # Example:
    # import requests
    # response = requests.request(
    #     method=request.method,
    #     url=target_url,
    #     headers=request.headers,
    #     data=request.get_data(),
    #     cookies=request.cookies,
    #     allow_redirects=False)
    # return response.content, response.status_code, response.headers.items()
    return f"Proxying to {target_url}"

if __name__ == '__main__':
    app.run(debug=True, port=8080, host='0.0.0.0')

```
5.  **Test Locally:**

    *   Run each microservice locally to ensure it works correctly.
    *   Test the API endpoints using tools like `curl` or Postman.
    *   Test the inter-service communication.

**Phase 3: Deployment to AWS EC2**

1.  **Create EC2 Instances:**
    *   Launch three EC2 instances in AWS.  One for each microservice.
    *   Choose an appropriate instance type (e.g., `t2.micro` or `t2.small`).
    *   Use an Amazon Linux 2 or Ubuntu AMI.
    *   Open the necessary ports (e.g., 5000, 5001, 5002) in the security groups for each instance to allow access from your machine and between the instances if needed.

2.  **Install Docker on EC2 Instances:**

    *   SSH into each EC2 instance.
    *   Update the package manager: `sudo yum update -y` (Amazon Linux 2) or `sudo apt update -y` (Ubuntu).
    *   Install Docker:

        *   **Amazon Linux 2:**
            ```bash
            sudo amazon-linux-extras install docker
            sudo systemctl start docker
            sudo systemctl enable docker
            sudo usermod -a -G docker ec2-user
            newgrp docker
            ```
        *   **Ubuntu:**
            ```bash
            sudo apt install docker.io -y
            sudo systemctl start docker
            sudo systemctl enable docker
            sudo usermod -a -G docker $USER
            newgrp docker
            ```

3.  **Build and Push Docker Images:**

    *   For each microservice:
        *   Navigate to the microservice directory (e.g., `microservices/auth_service`).
        *   Build the Docker image: `docker build -t your-dockerhub-username/auth_service .`
        *   Log in to Docker Hub: `docker login`
        *   Push the image to Docker Hub: `docker push your-dockerhub-username/auth_service`
        *   Repeat for the other microservices.

4.  **Run Docker Containers on EC2 Instances:**

    *   SSH into each EC2 instance.
    *   Pull the Docker image from Docker Hub: `docker pull your-dockerhub-username/auth_service`
    *   Run the Docker container: `docker run -d -p 5000:5000 your-dockerhub-username/auth_service`
    *   Repeat for the other microservices on their respective EC2 instances, changing the port accordingly.

5.  **Configure a Load Balancer (Optional but Recommended):**

    *   Create an Elastic Load Balancer (ELB) in AWS.
    *   Configure the ELB to route traffic to the EC2 instances based on the port.
    *   This will distribute traffic evenly and provide high availability.

6.  **Configure NGINX Reverse Proxy (Objective 1 Requirements):**

    *   Install NGINX on a separate EC2 instance or on the same instances as the microservices (less ideal for scalability).
    *   Configure NGINX to act as a reverse proxy, routing requests to the appropriate microservice based on the URL path.
    *   Example Nginx configuration:

    ```nginx
    server {
        listen 80;
        server_name yourdomain.com; # Replace with your domain

        location /auth/ {
            proxy_pass http://auth_service_ip:5000/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        location /catalog/ {
            proxy_pass http://catalog_service_ip:5001/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        location /purchase/ {
            proxy_pass http://purchase_service_ip:5002/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
    ```
    *   Obtain an SSL certificate (e.g., using Let's Encrypt) and configure Nginx to use it for HTTPS.

7.  **Testing:**
    *   Access your application through the Nginx reverse proxy (your domain).
    *   Test all API endpoints to ensure everything is working as expected.
    *   Test the communication between the microservices.

**Phase 4: Automating Deployment & Scaling (Objectives 2 & 3)**

1.  **Infrastructure as Code (IaC):**  Use tools like Terraform or CloudFormation to define your infrastructure as code.  This allows you to automate the creation and management of your EC2 instances, load balancers, and other AWS resources.

2.  **Continuous Integration and Continuous Delivery (CI/CD):**

    *   Set up a CI/CD pipeline using tools like Jenkins, CircleCI, or AWS CodePipeline.
    *   Automate the build, test, and deployment process.
    *   Whenever you push changes to your Git repository, the pipeline should automatically build new Docker images, push them to Docker Hub, and deploy them to your EC2 instances.

3.  **Auto-Scaling (Objective 2):**

    *   Create an Auto Scaling Group (ASG) in AWS.
    *   Configure the ASG to launch EC2 instances based on demand.
    *   Use a load balancer to distribute traffic across the instances in the ASG.

4.  **Kubernetes (Objective 3):**

    *   Consider using Kubernetes (EKS in AWS) to manage your microservices.
    *   Kubernetes provides features like service discovery, load balancing, and automated deployments.
    *   Create separate Kubernetes deployments for each microservice.
    *   Use Kubernetes services to expose the microservices to the outside world.
    *   Configure horizontal pod autoscaling (HPA) to automatically scale the number of pods based on CPU utilization or other metrics.

**Important Considerations:**

*   **Security:** Implement proper authentication and authorization for all API endpoints.  Use HTTPS to encrypt traffic.  Secure your databases.
*   **Monitoring:** Use tools like CloudWatch to monitor the health and performance of your microservices.
*   **Logging:** Implement centralized logging to collect logs from all microservices.
*   **Error Handling:** Implement proper error handling and retries.
*   **Testing:** Write unit tests, integration tests, and end-to-end tests to ensure the quality of your code.
*   **Configuration Management:** Use environment variables to configure your microservices.
*   **Service Discovery:** Use a service discovery mechanism (e.g., Consul or etcd) to allow microservices to find each other.
*   **API Gateway:** Consider using an API gateway to provide a single entry point for your application.  This can also handle tasks like authentication, authorization, and rate limiting.
*   **Database Migrations:** Use a database migration tool (e.g., Alembic) to manage database schema changes.

This is a complex process.  Start with a simple implementation and gradually add more features.  Don't be afraid to experiment and learn from your mistakes.  Good luck!
