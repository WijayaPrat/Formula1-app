FROM nginx:alpine

# hapus default nginx html
RUN rm -rf /usr/share/nginx/html/*

# copy semua file front-end ke root nginx
COPY . /usr/share/nginx/html

# nginx listen di port 80 di dalam container
EXPOSE 80

