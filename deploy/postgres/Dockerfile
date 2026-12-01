FROM postgres:19-alpine@sha256:cac45fb483caee3668946088a1c0532db89d5285c28dbfeac889b4068296e06f
# Apply available distribution fixes absent from the vendor image, then scan this artifact.
RUN apk upgrade --no-cache && apk add --no-cache su-exec && test -x /sbin/su-exec \
    && rm /usr/local/bin/gosu && ln -s /sbin/su-exec /usr/local/bin/gosu
