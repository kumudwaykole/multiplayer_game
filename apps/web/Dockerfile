# syntax=docker/dockerfile:1.7
# Build context: repository root (pnpm workspace). See compose.yaml.
ARG NODE_IMAGE=node:24.21.0-bookworm-slim

FROM ${NODE_IMAGE} AS build
ENV PNPM_HOME=/pnpm \
    PATH=/pnpm:$PATH \
    CI=true \
    PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1
RUN corepack enable && corepack prepare pnpm@10.34.4 --activate
WORKDIR /repo
COPY pnpm-lock.yaml pnpm-workspace.yaml package.json ./
COPY apps/web/package.json apps/web/
RUN --mount=type=cache,id=pnpm-store,target=/pnpm/store \
    pnpm install --frozen-lockfile --filter web
COPY apps/web/ apps/web/
RUN pnpm --filter web run build

# Static files behind Nginx, running as a non-root user on port 8080.
FROM nginxinc/nginx-unprivileged:1.30.5-alpine AS runtime
# The image's entrypoint substitutes BACKEND_URL in the template at startup.
# Keep the Compose default; Render can override this with its backend URL.
ENV BACKEND_URL=http://server:3000
COPY apps/web/nginx.conf /etc/nginx/templates/default.conf.template
COPY apps/web/security-headers.conf /etc/nginx/snippets/security-headers.conf
COPY --from=build /repo/apps/web/dist /usr/share/nginx/html
EXPOSE 8080
