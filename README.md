# Old Flurry Dev QA

This repository distributes client-side assets and runtime updates for the Old Flurry 64-bit Dev launcher. QA testers receive the launcher separately. Dev server access is managed separately from these public downloads.

- manifest.json selects the complete client asset package.
- client-runtime.json selects the Windows x64 runtime package.

The initial manifests pin the existing release packages as a baseline. For a QA update, upload a versioned release ZIP here, verify its download URL, size, and SHA-256, then update the corresponding QA manifest. Keep asset packages cumulative. Test the update on Dev before publishing a separate Live release.

Publish only approved client files here.
