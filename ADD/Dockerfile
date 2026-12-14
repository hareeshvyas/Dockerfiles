FROM almalinux:9
RUN dnf install nginx -y
RUN rm -rf /usr/share/nginx/html/*
ADD https://github.com/hareeshvyas/Dockerfiles/tree/main/Copy/qi/ /usr/share/nginx/html/
CMD ["nginx", "-g", "daemon off;"]