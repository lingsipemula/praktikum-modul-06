FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

# Dioptimasi pakai npm ci khusus production biar lebih ringan dan cepat
RUN npm ci --only=production

COPY . .

EXPOSE 3000

# Sudah diganti pakai app.js, puas?!
CMD ["node", "app.js"]