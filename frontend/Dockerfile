FROM node:22 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
FROM nginx:alpine
COPY --from=build /app/dist/ /tmp/dist/
RUN sh -c 'cp -r /tmp/dist/*/browser/* /usr/share/nginx/html/ 2>/dev/null || cp -r /tmp/dist/*/* /usr/share/nginx/html/'
EXPOSE 80
