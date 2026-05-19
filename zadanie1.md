# Polecenie buduje obraz, nadaje mu tag 'pogoda-app' kropka na końcu oznacza obecny katalog
docker build -t pogoda-app .

# Uruchamia kontener w tle (-d), mapuje port 8080 hosta na 8080 kontenera (-p) i nadaje nazwę 'moja_pogoda'
docker run -d -p 8080:8080 --name moja_pogoda pogoda-app
![alt text](image.png)
![alt text](image-1.png)
# Wyświetla logi (w tym datę uruchomienia, autora i port TCP) dla kontenera 'moja_pogoda'
docker logs moja_pogoda

# Sprawdzenie warstw obrazu
docker history pogoda-app

# Sprawdzenie całkowitego rozmiaru obrazu (powinno wyjść zaledwie ~6-8 MB!)
docker images pogoda-app