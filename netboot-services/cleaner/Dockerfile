FROM golang:1.27.4-alpine AS build
WORKDIR /app
COPY . .
RUN go test -v ./... -count=1
RUN CGO_ENABLED=0 go build -o cleaner

FROM alpine:3.24.4
WORKDIR /app
COPY --from=build /app/cleaner .
ENTRYPOINT ["/app/cleaner"]
