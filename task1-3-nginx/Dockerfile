FROM nginx:alpine

# Necesario para el HEALTHCHECK
RUN apk add --no-cache curl

# Metadatos
LABEL maintainer="diego.tuapellido@uag.mx"
LABEL version="1.1"
LABEL description="UAG Docker lab - Custom Nginx static site"

# Copiar HTML
COPY index.html /usr/share/nginx/html/

# Puerto de Nginx
EXPOSE 80

# Healthcheck simple
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
