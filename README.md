# 🚀 Kubernetes HPA Autoscaling Lab

This project demonstrates Horizontal Pod Autoscaler (HPA) in Kubernetes using CPU-based scaling under real load.

## 🔧 Tech Stack
- Kubernetes (kind)
- Metrics Server
- HPA (autoscaling/v2)
- BusyBox (load generator)
- PodDisruptionBudget

## 🎯 Features
- CPU-based autoscaling (50% target)
- Automatic scale up (1 → 8 pods)
- Automatic scale down
- Real-time load simulation
- High availability using PodDisruptionBudget

## 📁 Project Structure