
FROM nginx:alpine

# Copy application files
COPY index.html /usr/share/nginx/html/index.html

# Create data directory
RUN mkdir -p /app/data

# Declare volume
VOLUME ["/app/data"]

# Expose application port
EXPOSE 80

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]
