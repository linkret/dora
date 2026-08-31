# Koristi stari Debian image koji ima ugrađen Python 2.7 i OpenSSL 1.0.1
FROM python:2.7-slim-jessie

# Isključi interaktivne upite i postavi PyPI arhivu/ogledalo za Python 2
ENV DEBIAN_FRONTEND=noninteractive

# Promijeni repozitorije na Debian arhivu jer je Jessie 'End of Life'
RUN sed -i 's/deb.debian.org/archive.debian.org/g' /etc/apt/sources.list && \
    sed -i 's/security.debian.org/archive.debian.org/g' /etc/apt/sources.list && \
    sed -i '/jessie-updates/d' /etc/apt/sources.list

# Instaliraj potrebne sistemske pakete (uključujući MySQL klijent)
RUN apt-get update && apt-get install -y --force-yes \
    build-essential \
    libssl-dev \
    libffi-dev \
    mysql-client \
    libmysqlclient-dev \
    python-mysqldb \
    --no-install-recommends && \
    rm -rf /var/lib/apt/lists/*

# Postavi radni direktorij
WORKDIR /app

# Nadogradi pip i setuptools na zadnje verzije koje podržavaju Python 2.7
RUN pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org --upgrade "pip<10" "setuptools<45"

# Instaliraj točne i stabilne verzije paketa iz 2014. godine kako bi izbjegli konflikte
RUN pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org \
    "Django>=1.6,<1.7" \
    "django-ordered-listview" \
    "django_dajax" \
    "django-jquery" \
    "django-contrib-comments" \
    "django-registration<1.1" \
    "django-tagging" \
    "django-tagging-autocomplete" \
    "markdown<3.0"

# Instaliraj django_evolution preko easy_install (kako traži tvoja skripta)
RUN easy_install -U django_evolution

# Kopiraj cijeli projekt u kontejner
COPY . /app/

# Otvori Django port
EXPOSE 8000

# Pokreni razvojni poslužitelj
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]