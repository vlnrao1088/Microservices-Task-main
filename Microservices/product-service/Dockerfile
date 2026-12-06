# Use Node.js base image
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package file
COPY package.json .

# Install dependencies
RUN npm install

# Copy application code
COPY . .

# Expose application port
EXPOSE 3001

# Start the application
CMD ["node", "app.js"]