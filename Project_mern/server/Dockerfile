# ---------- Stage 1: deps ----------
# Use a pinned, small Node base image instead of "node:latest"
FROM node:20-alpine AS deps

# Everything from here happens inside /app in the image
WORKDIR /app

# Copy ONLY the dependency manifests first
COPY package.json package-lock.json ./

# Install dependencies deterministically, production-only
RUN npm ci --omit=dev

# ---------- Stage 2: runtime ----------
FROM node:20-alpine AS runtime

WORKDIR /app

# Run as a non-root user instead of the default root
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Bring in only the already-installed node_modules from the deps stage
COPY --from=deps /app/node_modules ./node_modules

# Now copy the actual application source
COPY . .

# Drop root privileges
USER appuser

# Document the port the app listens on
EXPOSE 5000

# Let Docker know how to check if this container is actually healthy
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD node -e "require('http').get('http://localhost:5000/posts', r => process.exit(r.statusCode < 500 ? 0 : 1)).on('error', () => process.exit(1))"

# Plain node in production, not nodemon (nodemon is a dev-only watcher)
CMD ["node", "index.js"]
