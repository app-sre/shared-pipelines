FROM registry.access.redhat.com/ubi9/ubi-minimal:9.9-1796072640@sha256:6b3eee1cd23c2a045648e963546a733110a5d53f190bce03157eff172d633892 as base
COPY LICENSE /licenses/LICENSE
USER 1001

FROM base as test
ENV ENVIRONMENT=test
RUN echo "test"

FROM base as prod
ENV ENVIRONMENT=prod
CMD ["echo", "prod run"]
