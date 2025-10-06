# Use Node.js official image
FROM node:18-alpine

# Set working directory
WORKDIR /usr/src/app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install system dependencies needed to build native modules (e.g., bcrypt)
RUN apk add --no-cache python3 make g++

# Install dependencies
RUN npm install --legacy-peer-deps

# Copy source code
COPY . .

# Build the NestJS app
RUN npm run build

# Expose API port
EXPOSE 3000

# Run the app
CMD ["npm", "run", "start:dev"]
