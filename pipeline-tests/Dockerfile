FROM registry.access.redhat.com/ubi9/ubi-minimal:9.9-1797315903@sha256:1d62b1883cb801db5602de69e125bc565651709dd454556f13a722b731445820 as base
COPY LICENSE /licenses/LICENSE
USER 1001

FROM base as test
ENV ENVIRONMENT=test
RUN echo "test"

FROM base as prod
ENV ENVIRONMENT=prod
CMD ["echo", "prod run"]
