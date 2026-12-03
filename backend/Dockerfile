
# 1. Use an official Node.js image as the base
FROM node:22-alpine

# 2. Set the working directory inside the container
WORKDIR /app

# 3. Copy dependency information first
COPY package*.json ./

# 4. Install production dependencies
RUN npm ci --omit=dev

# 5. Copy the remaining backend source code
COPY . .

# 6. Document the port used by the backend
EXPOSE 5000

# 7. Start the backend
CMD ["npm", "start"]
