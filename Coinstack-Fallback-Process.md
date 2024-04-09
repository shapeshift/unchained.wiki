## Overview

In the case of an upstream provider outage, we want an easy way to fall back to our own self hosted infrastructure to prevent user downtime. Conversely, we also want an easy way to cut back over to the upstream provider once the outage has been resolved. To manage these flows, we are going to leverage CircleCI. This process assumes you have access to approve and/or rerun deployment workflows for Unchained.

## General

- You can find the workflows under the `unchained` project on the `main` branch in CircleCI:  
![image](https://github.com/shapeshift/unchained/assets/35275952/f91d50da-fd18-49ce-9be1-8ee4fd24f615)

- The deployment pipeline will consist of two worflows:  
![image](https://github.com/shapeshift/unchained/assets/35275952/8bdb855b-86a7-4ccc-9b68-79c9c1817186)
  1. The standard `deploy-main` workflow to deploy new changes and optionally used to cut back over to the upstream provider in the case we had fallen back to our self hosted infrastructure.
  2. The new `deploy-fallback` workflow used to fall back to our self hosted infrastructure in the case of an upstream provider outage

- All workflow interaction will pertain to the most recent deployment which will be listed at the top by default

## Fallback Process

- Select the `deploy-fallback` workflow:  
![image](https://github.com/shapeshift/unchained/assets/35275952/bcd805c5-b6f4-44e5-b315-48a07eb8c0b8)

- Approve the necessary coinstacks for fallback:  
![image](https://github.com/shapeshift/unchained/assets/35275952/b94325ed-74fb-491e-93aa-9ee2ecfcd4a1)

- Confirm the approval:  
![image](https://github.com/shapeshift/unchained/assets/35275952/ef3b4fcf-e071-4f45-8a95-9d363f0d0ac9)

- Validate successful deployment to fallback infrastructure:  
![image](https://github.com/shapeshift/unchained/assets/35275952/203e33d7-4ba6-4c14-879a-fa208d6181ea)

## Fallback Process (Rerun)

- If the coinstack requiring fallback has already been run and the workflow is still in the "Needs Approval" stage, the workflow must be cancelled first before you are able to trigger a rerun:  
![image](https://github.com/shapeshift/unchained/assets/35275952/bc6b0f2c-20d1-440b-9805-50f57f5ce13e)

- Rerun the `deploy-fallback` workflow:  
![image](https://github.com/shapeshift/unchained/assets/35275952/8747fb13-7779-41fa-9964-962ae78ae496)
![image](https://github.com/shapeshift/unchained/assets/35275952/58b11f84-75cb-4460-93fb-cbf21d458945)

- Continue following the [Fallback Process](#fallback-process) above

## Restore Process

- Rerun the `deploy-main` workflow:  
![image](https://github.com/shapeshift/unchained/assets/35275952/9fdd5465-a185-44bb-b6cd-f0a18eabfe36)

- Select the `deploy-main` workflow now requiring approval:  
![image](https://github.com/shapeshift/unchained/assets/35275952/abc0d95b-fcd4-448a-adad-978b163062ee)

- Approve all coinstacks - this will ensure everything is cut back over to the upstream provider and also ensure the`deploy-main` workflow is left in a "Success" state:  
![image](https://github.com/shapeshift/unchained/assets/35275952/573bc694-69e5-47c8-ac04-3a3effa40c4d)

- Validate successful deployment of the `deploy-main` workflow:  
![image](https://github.com/shapeshift/unchained/assets/35275952/aa9eb111-7a69-49a7-8f27-b4b9daae96a5)
