FROM alpine:3.20

RUN apk add postgresql-client ansible py3-boto3 py3-botocore py3-psycopg2


WORKDIR /ansible
COPY docker/ansible/resources/* .

CMD ["ansible-playbook"]
