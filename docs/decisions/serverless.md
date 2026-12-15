# Decision: Azure Functions for image processing

**Status:** Current architecture; checked against `main`.

**Decision:** Keep the image-processing HTTP handler in Azure Functions, separate from the Express API. The API calls it with image metadata and a function key stored as an Azure Container Apps secret. The function uses the Node.js v4 programming model; the creation script configures Flex Consumption, 2,048 MB, up to 10 instances, and one concurrent HTTP request per instance by default.

## What the code actually does

The function validates positive dimensions and rejects requests above 50 megapixels. It returns four size/signature variants and reports processing time, cold-start state, and instance. However, `functions/src/image.js` currently creates a uniform placeholder pixel buffer: the client sends filename and dimensions, not image bytes. This is not yet real resizing of uploaded image content. The serverless decision applies to isolating CPU work, not to a completed image-upload pipeline.

A two-request staging measurement on 2026-11-13 recorded 1,045 ms cold and 229 ms warm total time. This is a sample, not a percentile or load test. Deployment is independent from the API; the workflow and Azure secret must both be healthy for uploads to work.

## Alternatives and consequences

Azure Functions was chosen because Azure already hosts the app and the function can scale independently. A larger serverless framework or another provider adds configuration without a current need. Function keys must stay in Azure secrets, not source or logs. The pixel-processing module is plain JavaScript, while the handler and deployment are Azure-specific.

## Vad som hade fått oss att byta

- Reassess the platform if a 100-upload staging test shows end-to-end p95 above 2 seconds.
- Do not treat image processing as complete until tests use actual image bytes and verify decoded output, not placeholder signatures.
