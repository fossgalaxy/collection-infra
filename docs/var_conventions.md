# Role Conventions

## OCI container related

Variables related to OCI container images

| Variable       | Purpose                  |
|----------------|--------------------------|
| `<role>_tag`   | Tag for the image pulled |
| `<role>_image` | The full image name for the service image |
| `<role>_container_engine` | The container engine to target |

## Service related

| Variable       | Purpose                               |
|----------------|---------------------------------------|
| `<role>_service` | The systemd service name for the role |
