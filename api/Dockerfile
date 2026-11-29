# Build stage
FROM golang:1.25-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o main ./cmd/api/main.go

# Run stage
FROM alpine:3.21
RUN adduser -D -u 1000 app && mkdir -p /app/uploads && chown -R app:app /app
WORKDIR /app
COPY --from=builder --chown=app:app /app/main .
COPY --from=builder --chown=app:app /app/docs ./docs
USER app
EXPOSE 8080
CMD ["./main"]
