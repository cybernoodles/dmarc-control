FROM ghcr.io/domainaware/parsedmarc:11.3.0@sha256:77578ac05e6bbeaf1ecd62ab5dd06fdd4c9aa32231037dadf184f8d076196cbe

USER root
COPY supervisor.py /usr/local/lib/parsedmarc-supervisor.py
COPY base.ini /etc/parsedmarc/base.ini
RUN chmod 0555 /usr/local/lib/parsedmarc-supervisor.py \
    && chmod 0444 /etc/parsedmarc/base.ini

USER parsedmarc

HEALTHCHECK --interval=20s --timeout=5s --start-period=20s --retries=5 \
  CMD ["python", "-c", "import os; pid=int(open('/tmp/parsedmarc.pid').read()); os.kill(pid, 0)"]

ENTRYPOINT ["python", "/usr/local/lib/parsedmarc-supervisor.py"]
