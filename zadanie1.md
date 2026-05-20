# Polecenie buduje obraz, nadaje mu tag 'pogoda-app' kropka na końcu oznacza obecny katalog
`
docker build -t pogoda-app .
`

# Uruchamia kontener w tle (-d), mapuje port 8080 hosta na 8080 kontenera (-p) i nadaje nazwę 'moja_pogoda'
`
docker run -d -p 8080:8080 --name moja_pogoda pogoda-app
`
![alt text](image.png)
![alt text](image-1.png)

# Wyświetla logi (w tym datę uruchomienia, autora i port TCP) dla kontenera 'moja_pogoda'
`
docker logs moja_pogoda

```
PS C:\Docker\Kolokwium1> docker logs moja_pogoda
Data uruchomienia: 2026-05-19 14:44:25 | Autor: KACPER SOKÓŁ | Port TCP nasłuchu: 8080
Data uruchomienia: 2026-05-20 10:18:46 | Autor: KACPER SOKÓŁ | Port TCP nasłuchu: 8080

What's next:
    View and search logs for all containers in one place
    with Docker Desktop's Logs view. docker-desktop://dashboard/logs
````

# Sprawdzenie warstw obrazu
`
docker history pogoda-app

```
PS C:\Docker\Kolokwium1> docker history pogoda-app
IMAGE          CREATED        CREATED BY                                      SIZE      COMMENT
1e71596d4fbb   19 hours ago   ENTRYPOINT ["/server"]                          0B        buildkit.dockerfile.v0
<missing>      19 hours ago   HEALTHCHECK &{["CMD" "/server" "-health"] "3…   0B        buildkit.dockerfile.v0
<missing>      19 hours ago   EXPOSE [8080/tcp]                               0B        buildkit.dockerfile.v0
<missing>      19 hours ago   COPY /app/server /server # buildkit             8.91MB    buildkit.dockerfile.v0
<missing>      19 hours ago   COPY /etc/ssl/certs/ca-certificates.crt /etc…   238kB     buildkit.dockerfile.v0
<missing>      19 hours ago   LABEL org.opencontainers.image.authors=Kacpe…   0B        buildkit.dockerfile.v0
```
`

# Sprawdzenie całkowitego rozmiaru obrazu
`
docker images pogoda-app

```
PS C:\Docker\Kolokwium1> docker images pogoda-app
                                                                                                                            i Info →   U  In Use
IMAGE               ID             DISK USAGE   CONTENT SIZE   EXTRA
pogoda-app:latest   1e71596d4fbb         13MB         3.83MB
```
`