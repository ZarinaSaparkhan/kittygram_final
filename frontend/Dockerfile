FROM node:22-bookworm-slim AS build
WORKDIR /app

COPY package.json package.json
COPY package-lock.json package-lock.json

RUN npm ci

COPY . .
RUN npm run build

FROM debian:bookworm-slim
COPY --from=build /app/build /app/build
