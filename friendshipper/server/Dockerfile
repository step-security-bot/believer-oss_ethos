FROM rust:1.88-bookworm@sha256:af306cfa71d987911a781c37b59d7d67d934f49684058f96cf72079c3626bfe0 AS builder
WORKDIR /app
COPY . .
RUN apt-get update && apt-get install -y \
    ca-certificates \
    libwebkit2gtk-4.1-dev \
    build-essential \
    curl \
    wget \
    file \
    libssl-dev \
    libxdo-dev \
    libgtk-3-dev \
    libayatana-appindicator3-dev \
    librsvg2-dev
RUN cargo build --release --bin friendshipper-server

FROM debian:bookworm@sha256:7dc1e2b39b0147079a16347915e9583cb2f239d4896fe2beac396b979e5c06a9 AS runner
WORKDIR /app
RUN apt-get update && apt-get install -y \
    ca-certificates \
    libssl-dev \
    pkg-config 
COPY --from=builder /app/target/release/friendshipper-server .
ENTRYPOINT ["./friendshipper-server"]
