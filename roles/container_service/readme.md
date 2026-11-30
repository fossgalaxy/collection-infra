# container_service

Generic "run one container as a service" role. Only the podman (systemd quadlet) engine is implemented. App roles keep their own
defaults and `vars/main.yml`, and pass the merged results in. See
`meta/argument_specs.yml` for every input.

Order of operations: validate, database (optional), volumes, secrets,
derived image (optional), container, daemon-reload, start or restart.

Not handled here: Traefik label generation, Keycloak client registration.
