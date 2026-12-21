# syntax=docker/dockerfile:1

# ---------- Build stage ----------
# Same Node major as .nvmrc. Pinned by digest; Dependabot bumps it.
FROM node:24-alpine@sha256:deb5d6677935319519001805859a80efb24b45a7e9e291f574809f3b938eba6f AS build

WORKDIR /app

# Install dependencies in their own layer so they are only re-installed when
# the manifests change, not on every source edit. The npm cache is kept in a
# BuildKit cache mount so repeated builds don't re-download packages.
COPY package.json package-lock.json .npmrc ./
RUN --mount=type=cache,target=/root/.npm npm ci

COPY . .

# Vite env vars are baked into the bundle at build time. Leave empty to use
# the default `/api` (routed by the runtime nginx below or your own proxy):
#   docker build --build-arg VITE_API_URL=https://api.example.com .
ARG VITE_API_URL=
ENV VITE_API_URL=$VITE_API_URL

RUN npm run build

# ---------- Runtime stage ----------
# Unprivileged nginx: runs as a non-root user and listens on 8080.
# Node is not needed at runtime — the app is static files.
FROM nginxinc/nginx-unprivileged:1.29-alpine@sha256:0c79d56aee561a1d81c63f00eee5fb5fe29279560cdc55e91425133104c7fbe6 AS runtime

COPY docker/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s \
  CMD wget -qO /dev/null http://127.0.0.1:8080/ || exit 1
