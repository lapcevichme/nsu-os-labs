FROM gcc:13-bookworm AS builder

WORKDIR /app

COPY Makefile .
COPY include/ include/
COPY lib/ lib/
RUN make libcommon

COPY apps/balancer/ apps/balancer/
RUN make balancer


FROM debian:bookworm-slim

RUN useradd -r -u 1000 -s /sbin/nologin appuser

WORKDIR /app
COPY --from=builder /app/apps/balancer/balancer ./apps/balancer/balancer
EXPOSE 8080

USER appuser

CMD ["./apps/balancer/balancer"]
