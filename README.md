# Kubernetes Monitoring Dashboard with Prometheus and Grafana

This project demonstrates **deployment and management of Kubernetes clusters** integrated with **Prometheus** and **Grafana** for real-time monitoring, performance tuning, and proactive alerting.

## Features

- Deploy sample applications in Kubernetes
- Monitor cluster metrics using Prometheus
- Visualize metrics via Grafana dashboards
- Configure alerts for proactive incident management
- Real-time performance tuning

## Deployment Steps

### 1. Deploy Sample App
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

### 2. Deploy Prometheus
kubectl apply -f k8s/prometheus/prometheus-config.yaml
kubectl apply -f k8s/prometheus/prometheus-deployment.yaml

### 3. Deploy Grafana
kubectl apply -f k8s/grafana/grafana-deployment.yaml
kubectl apply -f k8s/grafana/grafana-config.yaml

### 4. Access Dashboards
- Prometheus: http://<prometheus-service-ip>:9090
- Grafana: http://<grafana-service-ip>:3000 (admin/admin)
