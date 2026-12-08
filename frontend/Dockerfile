# SPY Salon - frontend (Next.js)
# Build context: spy/frontend
# ---- build stage ----
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
# The frontend auto-detects the browser origin at runtime (lib/api.ts),
# so a relative /api works through nginx from any host.
ARG NEXT_PUBLIC_BACKEND_URL=/api
ENV NEXT_PUBLIC_BACKEND_URL=$NEXT_PUBLIC_BACKEND_URL
ENV NODE_OPTIONS=--max-old-space-size=4096
RUN npm run build
# ---- runtime stage ----
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/.next ./.next
COPY --from=build /app/public ./public
COPY --from=build /app/next.config.js ./next.config.js
EXPOSE 3000
CMD ["npm", "start"]
