# Multi-stage build reduces final image size and attack surface by running tests in a builder image and shipping only production dependencies at runtime.
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm test

FROM node:20-alpine AS production

WORKDIR /app
ENV NODE_ENV=production

COPY package*.json ./
RUN npm ci --omit=dev

COPY --from=builder /app/server.js ./server.js

EXPOSE 3000
CMD ["node", "server.js"]
