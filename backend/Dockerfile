# SPY Salon - backend (Node 20, Express)
# Build context: spy/backend
# node:20-slim (Debian) because the backend uses sharp, a native module
# that has no prebuilt binary for Alpine/musl.
FROM node:20-slim
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
EXPOSE 5000
CMD ["node", "src/server.js"]
