FROM docker.elastic.co/logstash/logstash:8.17.3

COPY --chown=logstash:root config/logstash.yml /usr/share/logstash/config/logstash.yml
COPY --chown=logstash:root config/pipelines.yml /usr/share/logstash/config/pipelines.yml
COPY --chown=logstash:root pipeline/ /usr/share/logstash/pipeline/

USER logstash
