FROM golang:1.24.3-bookworm

ARG TARGETARCH
ARG HUGO_VERSION=0.167.0

RUN curl -fsSL "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_${HUGO_VERSION}_linux-${TARGETARCH}.tar.gz" \
      -o /tmp/hugo.tar.gz \
 && tar -C /usr/local/bin -xzf /tmp/hugo.tar.gz hugo \
 && rm -rf /tmp/hugo.tar.gz

WORKDIR /site

ENTRYPOINT ["hugo"]
