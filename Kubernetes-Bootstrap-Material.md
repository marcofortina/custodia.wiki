# Kubernetes Bootstrap Material

Use this page before installing the Helm chart. The repository source of truth is [docs/KUBERNETES_BOOTSTRAP_MATERIAL.md](https://github.com/marcofortina/custodia/blob/master/docs/KUBERNETES_BOOTSTRAP_MATERIAL.md).

## What must exist before Helm install

The chart expects Kubernetes Secrets for:

- API/Web mTLS: `custodia-mtls`;
- signer CA or lab file-backed signer material: `custodia-signer-ca`;
- server-to-signer mTLS: `custodia-signer-client`;
- Web TOTP/session material: `custodia-web-mfa`.

Generate Lite/lab bootstrap material from an operator workstation with `custodia-admin ca bootstrap-local`, including the internal signer Service DNS names and any external API/Web hostnames through repeated `--server-san` flags. The API server verifies the signer TLS certificate when enrollment signing calls the signer Service, so a certificate that only contains the external API/Web DNS name will break Kubernetes enrollment later. Conversely, external clients and browsers need the public API/Web hostname or IP in the same certificate plan when using ingress or gateway exposure. Create the Secrets with `kubectl create secret generic`, prepare/import the admin browser certificate package, then remove local temporary material unless it is archived in a protected evidence vault.


## Signer Service SANs

For the default Helm release `custodia` and chart name `custodia`, include these SANs when generating bootstrap material:

```bash
--server-san custodia-custodia-signer \
--server-san custodia-custodia-signer.custodia \
--server-san custodia-custodia-signer.custodia.svc
```

If `fullnameOverride`, `nameOverride` or a different Helm release name is used, compute the rendered signer Service name first and use that value instead.

## API/Web external SANs and ingress boundary

When API/Web are exposed through an ingress controller, gateway or load balancer, add the external DNS names or approved IP addresses to the server certificate SAN set during bootstrap. Keep the signer Service SANs as well; the same TLS material is used by the server and signer pods in the committed chart path.

The chart can render API/Web Ingress objects, but the platform still owns ingress class selection, mTLS/pass-through behavior, DNS, certificate trust distribution and network policy enforcement. Set `ingress.backendProtocolAcknowledged=true` only after the controller-specific HTTPS upstream behavior has been reviewed. Do not expose the signer through ingress.

## Namespace and prerequisites

Before creating Secrets, confirm the workstation has `docker`, `kubectl`, `helm`, `git`, `make`, `openssl` and a Go toolchain if building `custodia-admin` locally, then create the target namespace:

```bash
kubectl create namespace custodia --dry-run=client -o yaml | kubectl apply -f -
```

## Web MFA

Kubernetes installs must not rely on entering the pod to run `custodia-admin web totp configure`. Generate Web MFA material on the operator workstation and create a Secret with keys:

```text
totp-secret
session-secret
```

The committed Helm examples expect:

```yaml
web:
  mfaSecretName: custodia-web-mfa
  totpSecretKey: totp-secret
  sessionSecretKey: session-secret
```

## Optional non-secret bootstrap check Job

The Helm chart can render a bootstrap check Job with:

```yaml
bootstrapJob:
  enabled: true
```

Use it as a smoke-time validation hook only. The Job checks non-secret runtime wiring from chart values and ConfigMaps. It must not create or read Secret-backed material. CA/HSM custody, Web MFA material, mTLS Secrets, database credentials and Valkey credentials remain operator-owned prerequisites.

When this Job is enabled for a smoke run, set `CUSTODIA_BOOTSTRAP_JOB_REQUIRED=YES` before running [[Kubernetes Runtime Smoke|Kubernetes-Runtime-Smoke]] so completion is asserted.

## Admin browser certificate

Before deleting bootstrap material, create and import the admin browser certificate package from `admin.crt`, `admin.key` and `ca.crt`:

```bash
openssl pkcs12 -export \
  -in "$CUSTODIA_BOOTSTRAP_DIR/admin.crt" \
  -inkey "$CUSTODIA_BOOTSTRAP_DIR/admin.key" \
  -certfile "$CUSTODIA_BOOTSTRAP_DIR/ca.crt" \
  -out "$CUSTODIA_BOOTSTRAP_DIR/custodia-admin.p12" \
  -name "Custodia Admin"
```

Do not delete the temporary bootstrap directory before this package has been imported or archived according to your admin certificate custody policy.

## Full PKCS#11 signer delivery

For Full Kubernetes, `signer.keyProvider: pkcs11` is not enough. The signer container must actually contain or mount the command configured in `signer.pkcs11SignCommand`.

Accepted delivery models:

- `signer.pkcs11SignCommandDelivery: custom-image` when the helper is baked into a custom image;
- `signer.pkcs11SignCommandDelivery: volume` when `signer.extraVolumes` and `signer.extraVolumeMounts` deliver it at runtime.

The chart fails closed when Full PKCS#11 values omit the command delivery model. The stock `deploy/Dockerfile` image does not install `/usr/local/bin/custodia-pkcs11-sign`; if you select `custom-image`, verify that the image was extended and the command is present. The lab SoftHSM example imports the existing signer CA private key into a filesystem-backed token only to rehearse the PKCS#11 path. With production PKCS#11/HSM, do not treat the Lite/lab `ca.key` and `ca.pass` Secret keys as production requirements; private signing should remain behind the HSM/PKCS#11 command path.
