# Kafka

Event streaming
 Pub - sub model 
 have a producer and consumer
 Broker-> topis-> partition
 Many event-based solutions are based on Kafka. It is highly scalable, reliable and performant

 Kafka -> event que -> each event is described by a message
 The message is placed on the queue by one or more producers and read from the queue by one or more consumers. The messages can be read, sequentially, from the queue at any time in the future.

 caveats:

 Messages may appear out of expected sequence.
An application may read a message more than once.
Messages are available up until the point they are purged (a configurable time, defaulting to 1 week)

## Deploy Kafka cluster on KAS

Will use a A 3 broker Kafka cluster deployed to the AKS cluster
A NodePort service to expose the Kafka cluster to the host

process:
Namespace
First we will create the Kafka namespace:

kubectl create namespace kafka

Deployment
Now we will create the deployment file:

kafka-deployment.yml

apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: kafka
  namespace: kafka
  labels:
    app: kafka-app
spec:
  serviceName: kafka-svc
  replicas: 3
  selector:
    matchLabels:
      app: kafka-app
  template:
    metadata:
      labels:
        app: kafka-app
    spec:
      containers:
        - name: kafka-container
          image: doughgle/kafka-kraft
          ports:
            - containerPort: 9092
            - containerPort: 9093
          env:
            - name: REPLICAS
              value: '3'
            - name: SERVICE
              value: kafka-svc
            - name: NAMESPACE
              value: kafka
            - name: SHARE_DIR
              value: /mnt/kafka
            - name: CLUSTER_ID
              value: bXktY2x1c3Rlci0xMjM0NQ==
            - name: DEFAULT_REPLICATION_FACTOR
              value: '3'
            - name: DEFAULT_MIN_INSYNC_REPLICAS
              value: '2'
          volumeMounts:
            - name: data
              mountPath: /mnt/kafka
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes:
          - "ReadWriteOnce"
        resources:
          requests:
            storage: "1Gi"
---
apiVersion: v1
kind: Service
metadata:
  name: kafka-svc
  namespace: kafka
  labels:
    app: kafka-app
spec:
  type: NodePort
  ports:
    - name: '9092'
      port: 9092
      protocol: TCP
      targetPort: 9092
      nodePort: 30092
  selector:
    app: kafka-app

uses a StatefulSet to fix each replica’s network identity 
Uses a consistent Persistent Volume Claim (PVC) so if a broker fails, it can restart transparently