FROM scratch
COPY dist/test-go /test-go
HEALTHCHECK --interval=30s CMD ["/test-go"]
USER 65532:65532
ENTRYPOINT ["/test-go"]
