## AWS Deployment Strategy

### Phase 1 - Cost - Friendly Architecture 

The objective is to minimize the costs while making use of the cloud deployment. 

**Infrastructure**

- One EC2 instance (free tier)
- Docker Compose
- PostgreSQL database
- Redis cache
- [[NGINX]] Reverse Proxy 

Each GitHub Actions pipeline deploys it updated Docker container onto the same EC2 instance. 
### Phase 2 - Target Architecture

Once the system grows, additional AWS services will used in order to achieve the required non-functional requirements.


This architecture ensures:
- High availability
- Automatic scaling
- Improved fault tolerance
- Better performance
- Disaster recovery

# Connecting the Quality Targets

## 1. Availability (Target ≥ 99.5%)

### Phase 1

Availability is maintained through:

- Docker restart policies (`restart: always`)
- Spring Boot health checks
- Automated restart scripts

Although only one EC2 instance is used, failed containers restart automatically.

### Phase 2

Availability improves by introducing:

- Application Load Balancer
- Auto Scaling Group
- Multiple EC2 instances
- Multi-AZ Amazon RDS

If one EC2 instance fails, traffic is automatically redirected to another healthy instance.

## 2. Performance (Target ≤ 2 Seconds)

### Phase 1

Performance is achieved through:

- PostgreSQL indexing
- Redis caching
- Optimized SQL queries

These reduce database load and improve response times.

### Phase 2

Performance is further enhanced by:

- Amazon ElastiCache
- Amazon CloudFront

CloudFront delivers Angular static files from edge locations, reducing latency.

## 3. Scalability (Target 500+ Concurrent Users)

### Phase 1

Scaling is vertical.

Resources include:

- Single EC2 instance
- Docker Compose
- Dockerized microservices

Expected capacity:

- Approximately 100 concurrent users

### Phase 2

Scaling becomes horizontal using:

- Application Load Balancer
- Auto Scaling Group
- Multiple EC2 instances

AWS automatically launches additional EC2 instances during periods of high demand and removes them when traffic decreases.

## 4. Recovery (Target ≤ 5 Minutes)

### Phase 1

Recovery relies on:

- PostgreSQL database dumps
- AWS S3 backups
- Automatic Docker container restart

Failed containers restart automatically, while database backups enable restoration if needed.

### Phase 2

Recovery improves through:

- Automated Amazon RDS backups
- Multi-AZ failover

If the primary database fails, AWS promotes the standby database automatically, minimizing downtime.
