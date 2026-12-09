FROM registry.access.redhat.com/ubi9/ubi-minimal:9.9-1796753429@sha256:d529488be6796da23a6957df54c1ba7319372de0b1e35f941626998ccdbcfa2b as base
COPY LICENSE /licenses/LICENSE
USER 1001

FROM base as test
ENV ENVIRONMENT=test
RUN echo "test"

FROM base as prod
ENV ENVIRONMENT=prod
CMD ["echo", "prod run"]
