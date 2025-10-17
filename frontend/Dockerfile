FROM joaquinsr/php-app

    #DB_HOST tiene que apuntar al nombre del container (en caso de levantar con compose) o al DNS del recurso en 
    #AWS: para esto hay que usar Service Discovery en ECS y apuntar al Service Name.
ENV DB_HOST=db \
    DB_PORT=3306 \
    DB_DATABASE=sample \
    DB_USERNAME=sampleuser \
    DB_PASSWORD=samplepass \
    #DNS del recurso de AWS (ALB, EC2, etc) del cual el front espera comunicacion.
    VIRTUAL_HOST=<dnsdemiaplicacion>

# Copy your custom Apache virtual host config
COPY ./vhost.conf /etc/apache2/sites-available/myapp.conf

# Enable the site and disable the default site
RUN a2ensite myapp.conf && a2dissite 000-default.conf

# Optional: enable mod_rewrite or other modules if needed
RUN a2enmod rewrite

EXPOSE 80/tcp

CMD ["apache2-foreground"]