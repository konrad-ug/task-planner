FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
# Use npm install --omit=dev so build works without package-lock.json
RUN npm install --omit=dev

FROM node:20-alpine

WORKDIR /app

# Copy production dependencies from builder
COPY --from=builder /app/node_modules ./node_modules
COPY src/ ./src/
COPY package*.json ./

# Health check
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
  CMD node -e "require('http').get('http://localhost:5000/health', (r) => {if (r.statusCode !== 200) throw new Error(r.statusCode)})"

EXPOSE 5000

CMD ["npm", "start"]
