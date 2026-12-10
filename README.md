# slm-service-catalog-content

Default content of the service catalog of [Eclipse SLM](https://github.com/eclipse-slm/slm): service categories and
service offerings that the Service Management imports when it is installed (initializer of the Service Management).

| Path | Content |
|---|---|
| `service-categories.yaml` | service categories |
| `service-offerings/docker-compose/<offering>/` | offerings deployed with Docker Compose |
| `service-offerings/docker-container/<offering>/` | offerings deployed as a single container |
| `service-offerings/kubernetes/<offering>/` | offerings deployed to a Kubernetes cluster |

Each offering directory holds the offering definition (`fabos.yaml`), its deployment files and a cover image. The
Service Management reads a release of this repository by its tag (`X.Y.Z`).

Moved from `FabOS-AI/fabos-slm-service-registry-content` (history and tags kept).
