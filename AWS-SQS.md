## Policy
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "sqs:DeleteMessage",
                "sqs:GetQueueUrl",
                "sqs:ChangeMessageVisibility",
                "sqs:DeleteMessageBatch",
                "sqs:ReceiveMessage",
                "sqs:GetQueueAttributes",
                "sqs:ChangeMessageVisibilityBatch"
            ],
            "Resource": "arn:aws:sqs:eu-central-1:639870935710:dockerhub-webhook-events"
        }
    ]
}
```

## Docker Example
```bash
docker service create \
--name=docd \
--constraint node.role==manager \
--mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock \
--publish mode=host,target=8080 \
--limit-cpu=1 \
--limit-memory=200M \
jeggers/docd:x.y.z-SNAPSHOT \
--webhookevent.queue.awssqs.access-key=AKIAI7G4LXOXXXXXXXXX \
--webhookevent.queue.awssqs.secret-key=gSncr3r5IgdpRZgXXXXXXXXXXXXxKnKaxhfTC \
--webhookevent.queue.awssqs.region=eu-central-1 \
--webhookevent.queue.awssqs.queue-name=dockerhub-webhook-events
```