# Web Infrastructure Design

This project explores the design and architecture of web infrastructure, progressing from simple single-server setups to complex, scalable, and secure distributed systems.

## Project Overview

Understanding web infrastructure is crucial for building reliable, scalable, and secure web applications. This project covers the fundamental concepts and components of modern web infrastructure through four progressive tasks, each building upon the previous one.

## Learning Objectives

By completing this project, you will be able to:

- Draw comprehensive diagrams of web infrastructure stacks
- Explain the role and function of each component in a web infrastructure
- Understand system redundancy and high availability concepts
- Identify and address Single Points of Failure (SPOF)
- Design for scalability and performance
- Implement security best practices (firewalls, HTTPS/SSL)
- Configure monitoring and observability
- Understand load balancing algorithms and configurations
- Explain database replication and clustering (Primary-Replica/Master-Slave)
- Design multi-tier architectures with separated components

## Key Acronyms

- **LAMP**: Linux, Apache, MySQL, PHP/Python/Perl (common web stack)
- **SPOF**: Single Point of Failure
- **QPS**: Queries Per Second
- **HTTPS**: HyperText Transfer Protocol Secure
- **SSL/TLS**: Secure Sockets Layer / Transport Layer Security
- **DNS**: Domain Name System
- **HTTP**: HyperText Transfer Protocol
- **TCP/IP**: Transmission Control Protocol / Internet Protocol
- **HA**: High Availability
- **VIP**: Virtual IP Address

## Project Tasks

### Task 0: Simple Web Stack
**File**: `0-simple_web_stack`

Design a basic one-server web infrastructure hosting www.foobar.com.

**Components**:
- 1 server (8.8.8.8)
- 1 web server (Nginx)
- 1 application server
- 1 application files (code base)
- 1 database (MySQL)
- 1 domain name (foobar.com with www record)

**Key Concepts**:
- Understanding server roles
- DNS and domain name resolution
- Web server vs application server
- Basic client-server communication

**Issues Addressed**:
- Single Point of Failure (SPOF)
- Downtime during maintenance
- Inability to scale with traffic

---

### Task 1: Distributed Web Infrastructure
**File**: `1-distributed_web_infrastructure`

Design a three-server distributed infrastructure with load balancing.

**Components**:
- 1 load balancer (HAProxy)
- 2 servers with web + application + code base
- 1 database (MySQL) with Primary-Replica cluster

**Key Concepts**:
- Load balancing and distribution algorithms
- Active-Active vs Active-Passive setups
- Database replication (Primary-Replica/Master-Slave)
- Redundancy and availability

**Improvements**:
- Better traffic distribution
- Server redundancy
- Read scalability through database replication

**Remaining Issues**:
- Load balancer SPOF
- No security (firewalls, HTTPS)
- No monitoring

---

### Task 2: Secured and Monitored Web Infrastructure
**File**: `2-secured_and_monitored_web_infrastructure`

Design a secure three-server infrastructure with encryption and monitoring.

**Components**:
- 3 firewalls
- 1 SSL certificate for HTTPS
- 3 monitoring clients (Sumologic or similar)
- 3 servers with web + application + database components
- 1 load balancer

**Key Concepts**:
- Network security with firewalls
- HTTPS/SSL encryption
- Monitoring and observability
- Data collection and alerting
- Security best practices

**Improvements**:
- Traffic encryption
- Network security
- Visibility into system health
- Proactive issue detection

**Remaining Issues**:
- SSL termination at load balancer
- Single MySQL server for writes
- Monolithic servers (mixed components)

---

### Task 3: Scale Up
**File**: `3-scale_up`

Design an enterprise-grade infrastructure with component separation and clustered load balancers.

**Components**:
- 2 load balancers (HAProxy) in cluster configuration
- Dedicated web server tier (Servers 1-2)
- Dedicated application server tier (Servers 3-4)
- Dedicated database server (Server 5)

**Key Concepts**:
- Component separation and specialization
- Load balancer clustering for HA
- Multi-tier architecture
- Independent scaling
- Network segmentation

**Benefits**:
- No SPOF (clustered load balancers)
- Optimized hardware per component
- Independent tier scaling
- Enhanced security through segmentation
- Better performance and resource utilization

---

## Infrastructure Evolution

```
Task 0: Simple Stack
└── 1 server (all components)
    └── Issues: SPOF, no scaling, downtime

Task 1: Distributed
└── Load balancer + 2 servers + database replication
    └── Improvements: redundancy, load distribution
    └── Issues: LB SPOF, no security, no monitoring

Task 2: Secured & Monitored
└── Firewalls + HTTPS + monitoring
    └── Improvements: security, visibility
    └── Issues: SSL termination, mixed components

Task 3: Scale Up
└── Clustered LBs + separated tiers
    └── Improvements: HA, optimization, scalability
    └── Production-ready architecture
```

## Files in This Project

| File | Description |
|------|-------------|
| `README.md` | Project documentation and overview |
| `0-simple_web_stack` | Single-server infrastructure design |
| `1-distributed_web_infrastructure` | Multi-server distributed system |
| `2-secured_and_monitored_web_infrastructure` | Secure infrastructure with monitoring |
| `3-scale_up` | Enterprise-grade separated component architecture |

## Diagrams

Each task file contains:
1. **Mermaid Diagram**: Visual representation of the infrastructure (renders on GitHub)
2. **Image URL Placeholder**: Section to add links to uploaded diagram screenshots
3. **Component Explanations**: Detailed descriptions of each infrastructure component
4. **Issues Analysis**: Discussion of problems and limitations

## Key Technical Concepts

### Load Balancing
- Distribution algorithms (Round Robin, Least Connections, IP Hash)
- Active-Active vs Active-Passive configurations
- Session persistence and sticky sessions
- Health checks and failover

### Database Replication
- Primary-Replica (Master-Slave) architecture
- Replication lag and eventual consistency
- Read scaling strategies
- Write bottlenecks and solutions

### Security
- Firewalls and network segmentation
- SSL/TLS encryption and HTTPS
- SSL termination vs end-to-end encryption
- Defense in depth strategy

### Monitoring
- Metrics collection and aggregation
- Real-time alerting
- Performance monitoring (QPS, latency, error rates)
- Log management and analysis

### High Availability
- Eliminating Single Points of Failure
- Redundancy and failover
- Clustering and quorum
- Disaster recovery

### Scalability
- Horizontal scaling (adding more servers)
- Vertical scaling (upgrading server resources)
- Component separation and specialization
- Independent tier scaling

## Resources

### Network Basics
- TCP/IP protocol stack
- HTTP/HTTPS protocols
- DNS resolution
- Network layers and communication

### Servers
- Physical vs virtual servers
- Server roles and responsibilities
- Resource management (CPU, RAM, disk, network)
- Operating system fundamentals

### Web Servers
- Nginx configuration
- Apache HTTP Server
- Reverse proxy concepts
- Static vs dynamic content serving

### Application Servers
- Business logic execution
- Programming language runtimes
- Application frameworks
- Session management

### Databases
- Relational databases (MySQL, PostgreSQL)
- CRUD operations
- Database clustering and replication
- Performance optimization

### DevOps Concepts
- Infrastructure as Code
- Configuration management
- Continuous deployment
- Monitoring and alerting

## Usage Notes

### For Diagram Creation
1. **GitHub Rendering**: Mermaid diagrams render automatically on GitHub
2. **Screenshot Option**: Screenshot the rendered Mermaid diagram for image hosting
3. **Alternative Tools**: Use draw.io, Lucidchart, or other diagramming tools
4. **Image Hosting**: Upload to imgur.com or similar service

### For Whiteboarding Sessions
Each file contains all necessary information to explain:
- What each component does
- Why it's needed
- How components interact
- What problems exist
- How to improve the infrastructure

### For Learning
- Read tasks in order (0 → 1 → 2 → 3)
- Understand each component before moving forward
- Compare improvements between tasks
- Study the issues and how they're addressed

## Requirements

- Ability to draw/diagram the infrastructure
- Understanding of each component's role
- Ability to explain system redundancy
- Knowledge of mentioned acronyms
- Whiteboarding skills (no notes during presentation)

## Author

Holberton School - System Engineering & DevOps Project

## Additional Resources

- [NGINX Documentation](https://nginx.org/en/docs/)
- [HAProxy Documentation](http://www.haproxy.org/#docs)
- [MySQL Replication](https://dev.mysql.com/doc/refman/8.0/en/replication.html)
- [SSL/TLS Best Practices](https://wiki.mozilla.org/Security/Server_Side_TLS)
- [High Availability Concepts](https://en.wikipedia.org/wiki/High_availability)
- [Load Balancing Algorithms](https://www.nginx.com/blog/choosing-nginx-plus-load-balancing-techniques/)
- [Monitoring Best Practices](https://sre.google/sre-book/monitoring-distributed-systems/)

---

**Note**: This project focuses on infrastructure design and architectural concepts. Implementation details and specific configurations would be covered in subsequent DevOps and system administration projects.
