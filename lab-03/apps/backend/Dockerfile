FROM gcc:13-bookworm AS builder

WORKDIR /app

COPY Makefile .
COPY include/ include/
COPY lib/ lib/
RUN make libcommon

COPY apps/backend/ apps/backend/
RUN make backend

FROM debian:bookworm-slim

RUN useradd -r -u 1000 -s /sbin/nologin appuser

WORKDIR /app
COPY --from=builder /app/apps/backend/backend ./apps/backend/backend
EXPOSE 9000

USER appuser

CMD ["./apps/backend/backend"]

  
