# use the official node.js 18 image with alpine linux as the base image

FROM node:18-alpine

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm ci --only=production

COPY . .

# set production mode, run as non-root for security
ENV NODE_ENV=production
RUN chown -R node:node /usr/src/app
USER node

EXPOSE 3000

CMD ["node", "src/server.js"]