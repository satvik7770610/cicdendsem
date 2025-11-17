# frontend Dockerfile (handles build/ or dist/)
FROM node:18 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install --legacy-peer-deps
COPY . .
RUN npm run build

RUN mkdir -p /app/out && \
    if [ -d /app/build ]; then cp -a /app/build/. /app/out/; \
    elif [ -d /app/dist ]; then cp -a /app/dist/. /app/out/; \
    else echo "ERROR: no build output found"; exit 1; fi

FROM nginx:alpine
COPY --from=build /app/out /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
