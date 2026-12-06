FROM roundcube/roundcubemail:latest

# Activer le module Apache Headers
RUN a2enmod headers

# Copier la configuration des en-têtes de sécurité
COPY security-headers.conf /etc/apache2/conf-available/security-headers.conf

# Désactiver la configuration Apache par défaut
RUN a2disconf security

# Activer notre configuration de sécurité
RUN a2enconf security-headers

# Appliquer les paramètres Apache après les autres configurations
RUN printf '\n# Configuration de sécurité personnalisée\nServerTokens Prod\nServerSignature Off\n' >> /etc/apache2/apache2.conf

# Désactiver l'exposition de la version PHP
RUN echo "expose_php = Off" > /usr/local/etc/php/conf.d/security.ini

# Configurer les cookies de session
RUN echo "session.cookie_samesite = Lax" > /usr/local/etc/php/conf.d/session-security.ini
