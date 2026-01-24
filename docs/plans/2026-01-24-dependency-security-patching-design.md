# Dependency Security Patching Design

**Date**: 2026-01-24
**Status**: Approved

## Overview

Conservative two-phase approach to patch 7 dependency vulnerabilities (2 moderate, 4 high, 1 critical) including critical Next.js security issues.

## Current Vulnerabilities

- **glob** (high): Command injection via CLI
- **js-yaml** (moderate): Prototype pollution in merge
- **lodash** (moderate): Prototype pollution in _.unset and _.omit
- **next** (critical): SSRF, RCE, source code exposure, DoS vulnerabilities
- **playwright** (high): Unverified SSL certificates during browser downloads
- **tar** (high): Arbitrary file overwrite and symlink poisoning

## Strategy

### Phase 1: Safe Automatic Fixes
- Run `npm audit fix` for semver-compatible updates
- Patches: glob, js-yaml, lodash, playwright, tar
- No breaking changes expected

### Phase 2: Forced Next.js Update
- Run `npm audit fix --force`
- Updates Next.js 15.4.6 → 15.5.9 (outside dependency range)
- Addresses critical vulnerabilities (SSRF, RCE, DoS, source code exposure)
- Requires testing for breaking changes

### Validation Between Phases
- Full test suite after each phase
- Build verification
- Manual smoke testing for Phase 2

## Execution Steps

### Pre-Patching
1. Commit uncommitted changes
2. Create branch: `security/patch-dependencies`
3. Document baseline: `npm list --depth=0 > pre-patch-versions.txt`
4. Run baseline tests

### Phase 1
1. Run `npm audit fix`
2. Review package-lock.json changes
3. Run `npm run test:all`
4. Run `npm run build`
5. Commit: "update dependencies for security vulnerabilities"

### Phase 2
1. Run `npm audit fix --force`
2. Review Next.js changelog for breaking changes
3. Run full test suite
4. Manual testing: dev server, fractal rendering
5. Commit: "update next.js to 15.5.9 for critical security fixes"

## Rollback Strategy

- Phase 1 fails: `git reset --hard HEAD` (before commit)
- Phase 2 fails: `git reset --hard HEAD~1` (revert to post-Phase 1)
- Later issues: `git revert <commit-hash>` or cherry-pick fixes
- Keep branch until production verification

## Validation Checklist

### Test Suite
- [ ] Unit tests pass (29 tests)
- [ ] E2E tests pass
- [ ] Test coverage unchanged

### Functional Testing
- [ ] Dev server starts without errors
- [ ] Mandelbrot fractal renders
- [ ] Julia fractal renders
- [ ] Burning Ship fractal renders
- [ ] WebGL context initializes
- [ ] dat.GUI controls work (zoom, pan, colors)
- [ ] Performance unchanged

### Build Validation
- [ ] Production build completes
- [ ] No new warnings/errors
- [ ] Build size stable
- [ ] Production server starts

## Documentation

Create `docs/security/2026-01-24-dependency-patch.md` with:
- Vulnerabilities addressed
- Versions updated
- Test results
- Issues encountered

## Success Criteria

- All tests pass
- No console errors
- Fractal rendering identical
- npm audit shows 0 vulnerabilities or acceptable remaining
