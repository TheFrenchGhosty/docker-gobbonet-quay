FROM docker.io/library/golang:1.27-alpine AS build

WORKDIR /src
RUN apk --no-cache add git ca-certificates bash && \
    git clone --depth=1 --branch main https://github.com/ElodineOfficial/gobbonet.git . && \
    go mod download && \
    bash scripts/stage-web.sh && \
    VERSION="$(tr -d '[:space:]' < VERSION)-$(git rev-parse --short HEAD)" && \
    CGO_ENABLED=0 go build -trimpath \
      -ldflags "-s -w -X github.com/ElodineOfficial/GobboNet/internal/version.Version=$VERSION" \
      -o /src/gobbonet ./cmd/gobbonet

FROM scratch
WORKDIR /app
COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=build /src/gobbonet .
COPY --from=build /src/catalog/models.ini ./models.ini
EXPOSE 9066
VOLUME ["/data"]
ENV GOBBONET_CONFIG=/data/config.toml \
    GOBBONET_DATA_DIR=/data
ENTRYPOINT ["/app/gobbonet"]
