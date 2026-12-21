FROM node:22-alpine AS base 
WORKDIR /usr/local/app
COPY package*.json ./

FROM base AS deps
RUN npm ci --omit=dev && npm cache clean --force 

FROM base AS dev 
RUN npm ci && npm install -g nodemon && mv node_modules /node_modules
ENV PORT=3000
CMD ["nodemon", "--inspect=0.0.0.0", "server.js"]

FROM node:22-alpine AS prod 
RUN apk add --no-cache tini 
WORKDIR /usr/local/app
ENV NODE_ENV=production PORT=3000
COPY --from=deps /usr/local/app/node_modules ./node_modules
COPY server.js ./
COPY views ./views
USER node
EXPOSE 3000
HEALTHCHECK --interval=15s --timeout=3s CMD wget -q0- http://localhost:3000/ || exit 1
ENTRYPOINT [ "/sbin/tini", "--" ]
CMD ["node", "server.js"]