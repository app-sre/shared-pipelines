FROM registry.access.redhat.com/ubi9/ubi-minimal:9.9-1796838022@sha256:597d58634e145d840c1508f8c4997e4b3e3a946447f50ab45324ebfcc4769e69 as base
COPY LICENSE /licenses/LICENSE
USER 1001

FROM base as test
ENV ENVIRONMENT=test
RUN echo "test"

FROM base as prod
ENV ENVIRONMENT=prod
CMD ["echo", "prod run"]
