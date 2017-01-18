# Cloud Key Managment System Backend

## Set up
1. [Enable API in cloud console for your project](https://cloud.google.com/kms/docs/quickstart)
2. [Create encryption key.](https://cloud.google.com/kms/docs/creating-keys)
```bash
APPENGINE_SERVICE_ACCOUNT=""
if [ -z "$APPENGINE_SERVICE_ACCOUNT" ]; then
    echo "APPENGINE_SERVICE_ACCOUNT is empty. copy from pantheon console"
    exit 1
fi

# constants from cloud_kms.py
KEYRING_NAME="keyring2"

gcloud components repositories add \
    https://storage.googleapis.com/cloudkms-eap-resources/gcloud/components-2.json
gcloud components update alpha beta -q
gcloud auth login -q

gcloud alpha kms keyrings create $KEYRING_NAME

for KEY_NAME in provisioning luks duplicity bitlocker filevault; do
  gcloud alpha kms cryptokeys create $KEY_NAME \
    --keyring $KEYRING_NAME \
    --purpose encryption

  gcloud alpha kms cryptokeys add-iam-policy-binding \
    $KEY_NAME --keyring $KEYRING_NAME \
    --member serviceAccount:$APPENGINE_SERVICE_ACCOUNT \
    --role roles/cloudkms.cryptoKeyEncrypterDecrypter
done
```
3. (Your App Engine service account has to be able access the API.)[https://cloud.google.com/kms/docs/iam]

