FROM gcc:13-bookworm AS builder

WORKDIR /app

COPY Makefile .
COPY include/ include/
COPY lib/ lib/
RUN make libcommon

COPY apps/loadgen/ apps/loadgen/
RUN make loadgen


FROM debian:bookworm-slim

RUN useradd -r -u 1000 -s /sbin/nologin appuser

WORKDIR /app
COPY --from=builder /app/apps/loadgen/loadgen ./apps/loadgen/loadgen

USER appuser

CMD ["./apps/loadgen/loadgen"]
