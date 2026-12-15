# Standard image hadron mit k3s:
`quay.io/kairos/hadron:v0.6.3-standard-amd64-generic-v4.7.0-k3s-v1.37.2-k3s1`

# Anmerkung zu cloud-init
Wir nutzen cloud init nicht, da das OS komplett deklarativ und individuell über auroraboot zusammengebaut werden kann. Dadurch gibt es nur eine generische iso/disk, die direkt fertig auf alles zugeschnitten ist. Diese kann mit auroraboot direkt zugeschnitten auf das Zielgerät gebaut werden.

# Physische Iso bauen für USB Stick:
Einmal den einen Tag von `quay.io/kairos/auroraboot` (`v4.9.1`) aktualisieren und einmal `quay.io/kairos/hadron` tag (`v0.6.3-standard-amd64-generic-v4.9.1-k3s-v1.37.3-k3s1`) ändern.
```shell
docker run --rm --network host \
  -v "$PWD/build:/output" \
  -v "$PWD/cloud-config.yaml:/config.yaml" \
  quay.io/kairos/auroraboot:v4.9.1 \
  build-iso --cloud-config /config.yaml --output /output/ oci:quay.io/kairos/hadron:v0.6.3-standard-amd64-generic-v4.9.1-k3s-v1.37.3-k3s1
```

# Example für Hypervisor image (experimentel. Command noch nicht verifiziert)
```shell
docker run --rm --privileged \
  -v "$PWD/build:/output" \
  -v "$PWD/cloud-config.yaml:/config.yaml" \
  quay.io/kairos/auroraboot:v4.7.0 \
  --cloud-config /config.yaml \
  --set "disable_netboot=true" \
  --set "disable_http_server=true" \
  --set "container_image=oci:quay.io/kairos/hadron:v0.5.1-standard-amd64-generic-v4.3.0-k3s-v1.36.4-k3s1" \
  --set "disk.efi=true" \
  --set "disk.size=20480" \
  --set "state_dir=/output"
```


# Updates manuell
### Beispielupdate mit neuerem Tag
```shell
sudo kairos-agent state
sudo kubectl get nodes

# Bei Tag auswahl, muss NUR drauf geachtet werden, dass k3s genau einen minor step vorwärts macht. Hadron oder Kairos version sind egal.
sudo kairos-agent upgrade --source oci:quay.io/kairos/hadron:v0.6.3-standard-amd64-generic-v4.7.0-k3s-v1.37.2-k3s1

sudo reboot

sudo kairos-agent state
sudo kubectl get nodes
```

# Todo
Updates über Kairos Operator über Kubernetes API steuern
