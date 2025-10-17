# JPortfolio

Portfolio of my work

## Running with Docker

### Prerequisites
- Docker installed on your machine
- Docker Compose (optional, but recommended)

### Building and Running the Container

#### Using Docker Compose (Recommended)

1. Build and run the container:
   ```bash
   docker-compose up --build
   ```

2. Access the application at http://localhost:8080

3. To stop the container:
   ```bash
   docker-compose down
   ```

#### Using Docker Directly

1. Build the Docker image:
   ```bash
   docker build -t jportfolio .
   ```

2. Run the container:
   ```bash
   docker run -p 8080:80 jportfolio
   ```

3. Access the application at http://localhost:8080

### Development

For development, you can still use the standard npm commands:

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```

3. Build for production:
   ```bash
   npm run build
   ```
