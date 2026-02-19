# Dockerfile
FROM nginx:1.25.2-alpine-slim

# Copy custom nginx configuration
COPY nginx/nginx.conf /etc/nginx/nginx.conf

# Copy SSL certificates
COPY nginx/ssl-cert.crt /etc/nginx/certs/ssl-cert.crt
COPY nginx/ssl-key.key /etc/nginx/certs/ssl-key.key

# Create certs directory and set permissions
RUN mkdir -p /etc/nginx/certs && \
    chmod 644 /etc/nginx/certs/ssl-cert.crt && \
    chmod 600 /etc/nginx/certs/ssl-key.key

# Expose ports
EXPOSE 80 443 

# Start nginx
CMD ["nginx", "-g", "daemon off;"]