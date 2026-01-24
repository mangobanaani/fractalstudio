# Dependency Security Patch - January 24, 2026

## Summary

Applied two-phase security patching to resolve 7 vulnerabilities (2 moderate, 4 high, 1 critical).

## Vulnerabilities Addressed

### Phase 1 - Safe Fixes
- **glob** (high): Command injection via CLI → Updated to 10.5.0
- **js-yaml** (moderate): Prototype pollution → Updated to 4.1.1
- **lodash** (moderate): Prototype pollution → Updated to 4.17.23
- **playwright** (high): Unverified SSL certificates → Updated to 1.58.0
- **tar** (high): File overwrite and symlink poisoning → Updated to 7.5.6

### Phase 2 - Forced Updates
- **Next.js** (critical): SSRF, RCE, DoS, source code exposure → Updated 15.4.6 to 15.5.9

## Versions Updated

```
fractalstudio@0.1.0 /Users/pekka/Documents/fractalstudio
├── @emnapi/core@1.4.5 extraneous
├── @emnapi/runtime@1.4.5 extraneous
├── @emnapi/wasi-threads@1.0.4 extraneous
├── @eslint/eslintrc@3.3.1
├── @jest/environment@30.0.5
├── @napi-rs/wasm-runtime@0.2.12 extraneous
├── @playwright/test@1.58.0
├── @tailwindcss/postcss@4.1.11
├── @testing-library/jest-dom@6.6.4
├── @testing-library/react@16.3.0
├── @tybys/wasm-util@0.10.0 extraneous
├── @types/dat.gui@0.7.13
├── @types/gl-matrix@2.4.5
├── @types/jest@30.0.0
├── @types/node@20.19.10
├── @types/react-dom@19.1.7
├── @types/react@19.1.9
├── @types/three@0.179.0
├── dat.gui@0.7.9
├── eslint-config-next@15.4.6
├── eslint@9.33.0
├── gl-matrix@3.4.4
├── jest-environment-jsdom@30.0.5
├── jest@30.0.5
├── next@15.5.9
├── react-dom@19.1.0
├── react@19.1.0
├── tailwindcss@4.1.11
├── three@0.179.1
└── typescript@5.9.2
```

## Test Results

- Unit tests: ✓ 29 passing
- E2E tests: ✓ 45 total (42 passing, 3 failing - matches baseline)
- Build: ✓ Success
- Manual testing: ✓ All fractal types render correctly

## Issues Encountered

During Phase 2 manual testing, discovered and fixed a pre-existing bug:
- **Issue**: Framebuffer blit feedback loop in direct rendering mode
- **Fix**: Added null check before blitFramebuffer call (commit 374811d)
- **Impact**: Resolved WebGL errors, improved rendering stability

## Post-Patch Status

npm audit: 0 vulnerabilities
