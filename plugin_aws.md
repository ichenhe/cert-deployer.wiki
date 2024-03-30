# AWS

## Permission Requirement

To manipulate your AWS assets, the account used in cert-deployer needs some permissions based on the asset type you want to deploy to. For security reasons, it is highly recommended to create subusers using [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/security-creds.html) instead of using the root account.

Some services can only reference certificates in ACM (AWS Certificate Manager) and cannot manage certificates themselves. For these services, access to the ACM is also required.

| Service    | Permissions Required                                      |
| ---------- | --------------------------------------------------------- |
| CloudFront | `AWSCertificateManagerFullAccess`, `CloudFrontFullAccess` |

## CloudFront

CloudFront is AWS's CDN service. CloudFront doesn't manage certificates itself but reference them in ACM. 

Certificate can only be deployed to CloudFront distributions with alias domain name. This is because the default domain is managed by AWS (e.g. `d2hfsex3e3s35o.cloudfront.net`) and normally you don't want to customise the https certificate of it.

The deployment to CloudFront follows the following setps:

1. Try to find the cert in ACM using serial number.
2. If not exist, import the cert to ACM.
3. Update the CloudFront distribution to use the cert in ACM.
4. Delete the previously used cert from ACM if:
   - It is managed by the tool, and
   - It is not used by other services.

All certificates imported to ACM by the tool will have a tag `_cert-deployer.flag` to identify that this certificate is managed by cert-deployer. Do NOT edit or remove the tag.
