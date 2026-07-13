# ---------- Stage 1: build ----------
FROM node:20-alpine AS build

WORKDIR /app

# Copy manifests first so this layer is cached unless deps change
COPY package.json package-lock.json ./

# Install ALL deps here (react-scripts is needed to build)
RUN npm ci

# Copy the rest of the CRA source
COPY . .

# Produce the static production bundle in /app/build
RUN NODE_OPTIONS=--openssl-legacy-provider npm run build

# ---------- Stage 2: serve ----------
FROM nginx:1.27-alpine AS serve

# Remove the default nginx welcome page config
RUN rm -rf /usr/share/nginx/html/*

# Copy ONLY the compiled static files from the build stage
COPY --from=build /app/build /usr/share/nginx/html

# Custom config so client-side routing (React Router) doesn't 404 on refresh
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -qO- http://localhost:80 || exit 1

CMD ["nginx", "-g", "daemon off;"]
