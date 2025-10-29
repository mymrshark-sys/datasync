FROM node:18-alpine

WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm install

# Copy source
COPY . .

EXPOSE 4000

# Use the dev script (nodemon) for local development; change to "npm start" for production
CMD ["npm", "run", "dev"]