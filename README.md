# Projeto-DevOps-Arquitetura-de-Software-Boas-Pr-ticas

name: CI-CD

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Node
        uses: actions/setup-node@v4
        with: node-version: '18'
      - name: Install & Test
        run: |
          npm ci
          npm test
      - name: Build Docker image
        run: |
          docker build -t ghcr.io/${{ github.repository_owner }}/taskflow:${{ github.sha }} .
      - name: Push to registry
        uses: docker/login-action@v2
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
        run: |
          docker push ghcr.io/${{ github.repository_owner }}/taskflow:${{ github.sha }}

Deploy

MVP simple: Docker + Docker Compose em uma VM (DigitalOcean, AWS EC2) ou Railway for PaaS.

Escala: Kubernetes (EKS/GKE/AKS) com Helm charts.

Dockerfile (exemplo para service Node)


FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --production
COPY . .
CMD ["node", "dist/index.js"]


docker-compose (local / staging)

version: "3.8"
services:
  api:
    build: ./services/tasks
    ports: ["3000:3000"]
    environment:
      - DATABASE_URL=postgres://...
  postgres:
    image: postgres:14
    environment: POSTGRES_USER: user



    Observability & Rollback

Logs centralizados (EFK), métricas (Prometheus + Grafana).

Health checks + readiness probes para K8s.

Rollback via imagem anterior (registry) ou kubectl rollout undo.

