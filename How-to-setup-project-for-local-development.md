## How to Set Up the Project for Local Development

### Prerequisites
- Ensure [Node.js](https://nodejs.org/en/download/package-manager) is installed on your machine.

### Installation Steps

1. **Clone the Repository**  
   Open your terminal and run the command to clone the project repository.
   ```bash
   git clone https://github.com/Sosokker/B2D-Ventures.git
   ```

2. **Navigate to the Project Directory**  
   Change your working directory to the newly cloned project folder.
   ```bash
   cd B2D-Ventures
   ```

3. **Set Up the Environment File**  
   Create a `.env` file by copying the existing `.env.example` file:

   - For **Mac/Linux**, use the command to copy the file.
   ```bash
   cp .env.example .env
   ```
   - For **Windows**, use the command to copy the file.
   ```bash
   copy .env.example .env
   ```

4. **Install Project Dependencies**  
   Run the command to install all required dependencies.
   ```bash
   npm install
   ```

5. **Start the Development Server**  
   Finally, start the development server with the command.
   ```bash
   npm run dev
   ```
