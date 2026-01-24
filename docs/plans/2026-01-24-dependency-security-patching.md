# Dependency Security Patching Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Patch 7 dependency vulnerabilities using conservative two-phase approach with validation between phases.

**Architecture:** Execute safe semver-compatible updates first (Phase 1), then forced Next.js update for critical vulnerabilities (Phase 2). Validate with full test suite between phases to isolate potential breaking changes.

**Tech Stack:** npm, Next.js 15.x, Jest, Playwright

---

## Task 1: Pre-Patching Setup

**Files:**
- Create: `pre-patch-versions.txt`

**Step 1: Verify clean working tree**

Run: `git status`
Expected: "nothing to commit, working tree clean"

**Step 2: Create security branch**

```bash
git checkout -b security/patch-dependencies
```

Expected: "Switched to a new branch 'security/patch-dependencies'"

**Step 3: Document baseline package versions**

```bash
npm list --depth=0 > pre-patch-versions.txt
```

Expected: File created with current package versions

**Step 4: Run baseline tests**

```bash
npm run test:all
```

Expected: All tests pass (29 unit tests + e2e tests)

**Step 5: Commit baseline documentation**

```bash
git add pre-patch-versions.txt
git commit -m "document pre-patch dependency versions"
```

---

## Task 2: Phase 1 - Safe Automatic Fixes

**Files:**
- Modify: `package-lock.json` (automatic)
- May modify: `package.json` (automatic)

**Step 1: Run npm audit fix**

```bash
npm audit fix
```

Expected: Updates for glob, js-yaml, lodash, playwright, tar

**Step 2: Review changes**

```bash
git diff package-lock.json
```

Expected: See updated versions for patched dependencies

**Step 3: Run full test suite**

```bash
npm run test:all
```

Expected: All tests pass (same count as baseline)

**Step 4: Verify build works**

```bash
npm run build
```

Expected: Build completes without errors

**Step 5: Check remaining vulnerabilities**

```bash
npm audit
```

Expected: Only Next.js vulnerabilities remain (critical)

**Step 6: Commit Phase 1 changes**

```bash
git add package-lock.json package.json
git commit -m "update dependencies for security vulnerabilities"
```

---

## Task 3: Phase 2 - Forced Next.js Update

**Files:**
- Modify: `package-lock.json` (automatic)
- Modify: `package.json` (automatic)

**Step 1: Run npm audit fix --force**

```bash
npm audit fix --force
```

Expected: Next.js updates from 15.4.6 to 15.5.9

**Step 2: Check Next.js changelog**

Visit: https://github.com/vercel/next.js/releases/tag/v15.5.9
Review breaking changes and migration notes

**Step 3: Review package changes**

```bash
git diff package.json package-lock.json
```

Expected: Next.js version updated, possibly other dependencies

**Step 4: Run full test suite**

```bash
npm run test:all
```

Expected: All tests pass

**Step 5: Verify build works**

```bash
npm run build
```

Expected: Production build completes successfully

**Step 6: Manual smoke test - dev server**

```bash
npm run dev
```

Open browser to http://localhost:3000
Expected: App loads without console errors

**Step 7: Manual smoke test - fractal rendering**

Test each fractal type:
- Mandelbrot set renders correctly
- Julia set renders correctly
- Burning Ship renders correctly
- WebGL context initializes
- dat.GUI controls respond (zoom, pan, color changes)

**Step 8: Verify all vulnerabilities resolved**

```bash
npm audit
```

Expected: 0 vulnerabilities or only acceptable remaining

**Step 9: Commit Phase 2 changes**

```bash
git add package.json package-lock.json
git commit -m "update next.js to 15.5.9 for critical security fixes"
```

---

## Task 4: Documentation

**Files:**
- Create: `docs/security/2026-01-24-dependency-patch.md`

**Step 1: Create security directory**

```bash
mkdir -p docs/security
```

**Step 2: Create patch documentation**

Create file: `docs/security/2026-01-24-dependency-patch.md`

```markdown
# Dependency Security Patch - January 24, 2026

## Summary

Applied two-phase security patching to resolve 7 vulnerabilities (2 moderate, 4 high, 1 critical).

## Vulnerabilities Addressed

### Phase 1 - Safe Fixes
- **glob** (high): Command injection via CLI → Updated to [version]
- **js-yaml** (moderate): Prototype pollution → Updated to [version]
- **lodash** (moderate): Prototype pollution → Updated to [version]
- **playwright** (high): Unverified SSL certificates → Updated to [version]
- **tar** (high): File overwrite and symlink poisoning → Updated to [version]

### Phase 2 - Forced Updates
- **Next.js** (critical): SSRF, RCE, DoS, source code exposure → Updated 15.4.6 to 15.5.9

## Versions Updated

[Paste output of: npm list --depth=0]

## Test Results

- Unit tests: ✓ [N] passing
- E2E tests: ✓ [N] passing
- Build: ✓ Success
- Manual testing: ✓ All fractal types render correctly

## Issues Encountered

[Document any issues found during patching]

## Post-Patch Status

npm audit: [0 vulnerabilities / list acceptable remaining]
```

**Step 3: Add actual version numbers**

Fill in placeholders with actual updated versions from npm list

**Step 4: Add test results**

Fill in actual test counts from test runs

**Step 5: Commit documentation**

```bash
git add docs/security/2026-01-24-dependency-patch.md
git commit -m "add security patch documentation"
```

---

## Task 5: Final Validation & Merge Preparation

**Files:**
- None (validation only)

**Step 1: Run complete test suite one final time**

```bash
npm run test:coverage
```

Expected: All tests pass with coverage report

**Step 2: Verify production build**

```bash
npm run build
npm start
```

Expected: Production server starts successfully

**Step 3: Review all commits**

```bash
git log main..HEAD --oneline
```

Expected: See 4 commits (baseline, phase1, phase2, docs)

**Step 4: Push branch**

```bash
git push -u origin security/patch-dependencies
```

**Step 5: Ready for merge**

Branch is ready to merge to main or create PR if required by workflow.

---

## Rollback Procedures

If issues discovered post-merge:

**Option 1: Revert specific commit**
```bash
git revert <commit-hash>
```

**Option 2: Revert all changes**
```bash
git revert HEAD~3..HEAD
```

**Option 3: Cherry-pick Phase 1 only**
```bash
git checkout main
git cherry-pick <phase-1-commit-hash>
```

---

## Success Criteria Checklist

- [ ] All 7 vulnerabilities patched
- [ ] All unit tests pass (29 tests)
- [ ] All E2E tests pass
- [ ] Production build succeeds
- [ ] Mandelbrot fractal renders
- [ ] Julia fractal renders
- [ ] Burning Ship fractal renders
- [ ] No console errors in dev/prod
- [ ] WebGL initialization works
- [ ] dat.GUI controls functional
- [ ] Documentation complete
- [ ] npm audit clean
