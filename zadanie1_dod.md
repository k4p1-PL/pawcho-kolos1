# Zadanie 1 - Część Nieobowiązkowa

Rozwiązanie realizuje wymagania na max.+50%. Zbudowano obraz dla platform `linux/arm64` oraz `linux/amd64`, użyto buildera `docker-container` oraz wdrożono cache (`inline` i `registry`).

## 1. Analiza podatności na zagrożenia (CVE)
Zgodnie z wymaganiami, obraz został sprawdzony narzędziem Docker Scout. 

**Polecenie:**
`docker scout cves pogoda-app`

**Wynik polecenia:**

![alt text](image-2.png)


## 2. Utworzenie buildera (docker-container)

Aby obsłużyć budowanie wieloarchitektoniczne, utworzono nowy builder.  

**Polecenia:**
`docker buildx create --name paco-builder --driver docker-container --use`

`docker buildx inspect --bootstrap`

**Wynik polecenia:**

![alt text](image-3.png)

## 3. Budowanie obrazu (Multi-arch & Cache)
Zbudowano obraz przeznaczony na dwie platformy sprzętowe z uwzględnieniem wykorzystania danych cache. Obrazy zostały od razu przesłane do repozytorium.

**Polecenie:**
`docker buildx build --platform linux/amd64,linux/arm64 --cache-from type=registry,ref=k4p1/pogoda-app:latest --cache-to type=inline -t k4p1/pogoda-app:latest --push .`

**Wynik polecenia:**

```
PS C:\Docker\Kolokwium1> docker buildx build --platform linux/amd64,linux/arm64 --cache-from type=registry,ref=k4p1/pogoda-app:latest --cache-to type=inline -t k4p1/pogoda-app:latest --push .   
[+] Building 164.5s (22/24)                                                                                       docker-container:paco-builder
 => [internal] load build definition from Dockerfile                                                                                       0.1s
 => => transferring dockerfile: 1.27kB                                                                                                     0.0s
 => [linux/arm64 internal] load metadata for docker.io/library/golang:alpine                                                               2.2s
 => [linux/amd64 internal] load metadata for docker.io/library/golang:alpine                                                               2.2s
 => [auth] library/golang:pull token for registry-1.docker.io                                                                              0.0s
 => [internal] load .dockerignore                                                                                                          0.0s
 => => transferring context: 2B                                                                                                            0.0s 
 => importing cache manifest from k4p1/pogoda-app:latest                                                                                   2.5s 
 => => inferred cache manifest type: application/vnd.oci.image.index.v1+json                                                               0.0s 
 => [linux/amd64 builder 1/5] FROM docker.io/library/golang:alpine@sha256:91eda9776261207ea25fd06b5b7fed8d397dd2c0a283e77f2ab6e91bfa7107  18.9s 
 => => resolve docker.io/library/golang:alpine@sha256:91eda9776261207ea25fd06b5b7fed8d397dd2c0a283e77f2ab6e91bfa71079d                     0.0s 
 => => sha256:1512b43389a873b0519ae3d6c1a3c4d9b19295b8e3330b040d95d73c50ba2f9e 124B / 124B                                                 0.5s 
 => => sha256:1a70bdedd442d430ea119cf8db8c0031b4eedeb5bde886892773876ded7629e8 67.29MB / 67.29MB                                          12.7s 
 => => sha256:17423c887b377ec28c3923bc88337384a7a0c1f2b50b7faf4912760e8d503ebb 290.24kB / 290.24kB                                         1.4s
 => => sha256:6a0ac1617861a677b045b7ff88545213ec31c0ff08763195a70a4a5adda577bb 3.86MB / 3.86MB                                             5.8s
 => => extracting sha256:6a0ac1617861a677b045b7ff88545213ec31c0ff08763195a70a4a5adda577bb                                                  0.2s
 => => extracting sha256:17423c887b377ec28c3923bc88337384a7a0c1f2b50b7faf4912760e8d503ebb                                                  0.1s
 => => extracting sha256:1a70bdedd442d430ea119cf8db8c0031b4eedeb5bde886892773876ded7629e8                                                  5.3s
 => => extracting sha256:1512b43389a873b0519ae3d6c1a3c4d9b19295b8e3330b040d95d73c50ba2f9e                                                  0.0s 
 => => extracting sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1                                                  0.0s 
 => [linux/arm64 builder 1/5] FROM docker.io/library/golang:alpine@sha256:91eda9776261207ea25fd06b5b7fed8d397dd2c0a283e77f2ab6e91bfa7107  17.8s
 => => resolve docker.io/library/golang:alpine@sha256:91eda9776261207ea25fd06b5b7fed8d397dd2c0a283e77f2ab6e91bfa71079d                     0.0s
 => => sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1 32B / 32B                                                   0.4s
 => => sha256:12e696fa36d88793f0869c86c611ba1d605ad3a2a7f60d00018579c8c2c9f935 125B / 125B                                                 0.4s
 => => sha256:99fa76ba696f7dc4b9e2330d4ae7c03a0f4b2c055caa94b353f7f600a6dab0c6 64.17MB / 64.17MB                                          11.6s
 => => sha256:ef948c355a7dc83c698cdbb853ce74cbea62b03bcdffec75a5ddd8453edb8fcc 292.86kB / 292.86kB                                         0.7s
 => => sha256:d17f077ada118cc762df373ff803592abf2dfa3ddafaa7381e364dd27a88fca7 4.20MB / 4.20MB                                             7.2s 
 => => extracting sha256:d17f077ada118cc762df373ff803592abf2dfa3ddafaa7381e364dd27a88fca7                                                  0.2s 
 => => extracting sha256:ef948c355a7dc83c698cdbb853ce74cbea62b03bcdffec75a5ddd8453edb8fcc                                                  0.1s 
 => => extracting sha256:99fa76ba696f7dc4b9e2330d4ae7c03a0f4b2c055caa94b353f7f600a6dab0c6                                                  5.9s 
 => => extracting sha256:12e696fa36d88793f0869c86c611ba1d605ad3a2a7f60d00018579c8c2c9f935                                                  0.0s 
 => => extracting sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1                                                  0.0s 
 => [internal] load build context                                                                                                          0.1s 
 => => transferring context: 2.52kB                                                                                                        0.0s 
 => [auth] k4p1/pogoda-app:pull token for registry-1.docker.io                                                                             0.0s 
 => [linux/arm64 builder 2/5] RUN apk --no-cache add ca-certificates                                                                       2.8s 
 => [linux/amd64 builder 2/5] RUN apk --no-cache add ca-certificates                                                                       1.7s 
 => [linux/amd64 builder 3/5] WORKDIR /app                                                                                                 0.1s 
 => [linux/arm64 builder 3/5] WORKDIR /app                                                                                                 0.0s 
 => [linux/arm64 builder 4/5] COPY main.go .                                                                                               0.0s 
 => [linux/amd64 builder 4/5] COPY main.go .                                                                                               0.0s 
 => [linux/arm64 builder 5/5] RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -ldflags="-w -s" -o server main.go                      130.1s 
 => [linux/amd64 builder 5/5] RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -ldflags="-w -s" -o server main.go                       15.5s 
 => [linux/amd64 stage-1 1/2] COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/                                       0.0s 
 => [linux/amd64 stage-1 2/2] COPY --from=builder /app/server /server                                                                      0.1s 
 => exporting to image                                                                                                                     8.8s 
 => => exporting layers                                                                                                                    0.4s 
 => => preparing layers for inline cache                                                                                                   0.0s 
 => => exporting manifest sha256:7059b2ae243719e76bf670a2382a633eed12d583c219e97b53e712f165d17629                                          0.0s 
 => => exporting config sha256:79b54770372d63603994cd5c8d4ffa36af9cc042ae1f2c822d01c655282d4879                                            0.0s 
 => => exporting attestation manifest sha256:def49421236402f3f7d7f03042f87adccdba98b42fab06a32492055aa606036f                              0.0s 
 => => exporting manifest sha256:9d045b54c7a07fa137857a663394d4e0a386080a60a52f58e2fdbe4cb4a71f06                                          0.0s 
 => => exporting config sha256:72a5b18d167e5be4daf83779409b897d4729e2f25e058460e46a8165876265eb                                            0.0s 
 => => exporting attestation manifest sha256:637e266b2aa9b34e7608ac261b1848e9f0310c8f3c18a30edc153b02cb358a86                              0.0s 
 => => exporting manifest list sha256:3c4c6499f55b85e3fd9cadf7429cce797cfcd838cceec3268954afe94fe9496b                                     0.0s 
 => => pushing layers                                                                                                                      3.7s 
 => => pushing manifest for docker.io/k4p1/pogoda-app:latest@sha256:3c4c6499f55b85e3fd9cadf7429cce797cfcd838cceec3268954afe94fe9496b       4.6s 
 => [auth] k4p1/pogoda-app:pull,push token for registry-1.docker.io                                                                        0.0s 

View build details: docker-desktop://dashboard/build/paco-builder/paco-builder0/rtnmbovnq8v26kr9hfa65x626
```

## 4. Weryfikacja manifestu
Potwierdzenie, że manifest zawiera deklaracje dla obu platform.

**Polecenie:**
`docker buildx imagetools inspect k4p1/pogoda-app:latest`

**Wynik polecenia:**
```
PS C:\Docker\Kolokwium1> docker buildx imagetools inspect k4p1/pogoda-app:latest
Name:      docker.io/k4p1/pogoda-app:latest
MediaType: application/vnd.oci.image.index.v1+json
Digest:    sha256:3c4c6499f55b85e3fd9cadf7429cce797cfcd838cceec3268954afe94fe9496b

Manifests:
  Name:        docker.io/k4p1/pogoda-app:latest@sha256:7059b2ae243719e76bf670a2382a633eed12d583c219e97b53e712f165d17629
  MediaType:   application/vnd.oci.image.manifest.v1+json
  Platform:    linux/amd64

  Name:        docker.io/k4p1/pogoda-app:latest@sha256:9d045b54c7a07fa137857a663394d4e0a386080a60a52f58e2fdbe4cb4a71f06
  MediaType:   application/vnd.oci.image.manifest.v1+json
  Platform:    linux/arm64

  Name:        docker.io/k4p1/pogoda-app:latest@sha256:def49421236402f3f7d7f03042f87adccdba98b42fab06a32492055aa606036f
  MediaType:   application/vnd.oci.image.manifest.v1+json
  Platform:    unknown/unknown
  Annotations:
    vnd.docker.reference.digest: sha256:7059b2ae243719e76bf670a2382a633eed12d583c219e97b53e712f165d17629
    vnd.docker.reference.type:   attestation-manifest

  Name:        docker.io/k4p1/pogoda-app:latest@sha256:637e266b2aa9b34e7608ac261b1848e9f0310c8f3c18a30edc153b02cb358a86
  MediaType:   application/vnd.oci.image.manifest.v1+json
  Platform:    unknown/unknown
  Annotations:
    vnd.docker.reference.digest: sha256:9d045b54c7a07fa137857a663394d4e0a386080a60a52f58e2fdbe4cb4a71f06
    vnd.docker.reference.type:   attestation-manifest
```