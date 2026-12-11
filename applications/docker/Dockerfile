FROM --platform=$BUILDPLATFORM node:24-bookworm AS build

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build -- -O -T -H -m

# ---

FROM nginx:stable-alpine

LABEL org.opencontainers.image.description="Serves the roBrowserLegacy web client."

COPY --from=build /app/dist/Web /usr/share/nginx/html
COPY <<EOF /etc/nginx/conf.d/default.conf
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    gzip on;
    gzip_types application/javascript;

    include /etc/nginx/robrowser.d/*.conf;
}
EOF
