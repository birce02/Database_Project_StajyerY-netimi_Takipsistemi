# Hafif bir web sunucusu olan Nginx'i kullanıyoruz
FROM nginx:alpine

# HTML ve JS dosyalarını Nginx'in yayın klasörüne kopyalıyoruz
COPY . /usr/share/nginx/html

# Nginx varsayılan olarak 80 portunda çalışır
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]