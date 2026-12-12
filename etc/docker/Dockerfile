FROM node:26-alpine AS builder

# Install dependencies
RUN apk update && apk upgrade

# Upgrade npm and Install pnpm
RUN npm install -g npm@latest
RUN npm install -g pnpm@latest-11

WORKDIR /app

# Build frontend
COPY code/ ./

RUN pnpm --dir . install
RUN pnpm --dir . build

# Production image
FROM node:26-alpine

COPY --from=builder /app/dist /app/
COPY --from=builder /app/node_modules /app/node_modules
COPY --from=builder /app/.env.example /app/.env
COPY code/config/routes.example.json /app/config/routes.json

EXPOSE 3000

WORKDIR /app
CMD ["node", "server.js"]