FROM node:12-alpine AS build

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --no-audit --no-fund

COPY . .

ENV NODE_OPTIONS=--max-old-space-size=1536

RUN npm run build

FROM nginx:alpine

COPY --from=build /app/dist/angular /usr/share/nginx/html

COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
