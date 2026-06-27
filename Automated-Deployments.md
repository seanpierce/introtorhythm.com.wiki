## Automated Deployments

Deployments are managed with GitHub Actions. There are separate, but congruent, actions set up for both staging and production environments. When merging into specific branches, the action will be triggered. 

### Staging

* Branch: `staging`
* [deploy-staging.yml](https://github.com/seanpierce/introtorhythm.com/blob/main/.github/workflows/deploy-staging.yml)
* URL - staging.introtorhythm.com

### Production

* Branch: `main`
* [deploy.yml](https://github.com/seanpierce/introtorhythm.com/blob/main/.github/workflows/deploy.yml)
* URL - introtorhythm.com