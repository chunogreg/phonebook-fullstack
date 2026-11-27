FROM node:24

WORKDIR /app

COPY package*.json ./

COPY . .

RUN npm ci

RUN npm run build

RUN npm install -g serve

CMD [ "serve", "-n", "dist" ]