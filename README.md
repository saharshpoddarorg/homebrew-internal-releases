# 📦 Homebrew Internal Releases

Centralized artifact repository for hosting compiled binaries, packaged scripts, and release assets for the company's private Homebrew tap.

This repository is intentionally designed to act as a lightweight **release artifact store** for internal tooling distributed through Homebrew.

---

## 🎯 Purpose

This repository acts purely as a storage bucket for versioned `.tar.gz` release assets.

By hosting compiled binaries and packaged scripts here, the primary Homebrew tap can remain:

- Lightweight
- Fast to clone
- Fast to update
- Easy to maintain
- Focused only on formula definitions

This separation keeps `brew update` fast by ensuring the Homebrew tap repository does not contain large binary artifacts.

> The Homebrew tap should contain formulas only. Release binaries should live here.

---

## ⚠️ Important Note

This repository **does not contain Homebrew formulas**.

It only hosts release artifacts consumed by formulas defined in the private Homebrew tap.

If you want to install the internal tools, use the primary Homebrew tap repository instead.

```bash
brew tap saharshpoddarorg/homebrew-internal
```

Once the tap is registered, install tools using standard Homebrew commands:

```bash
brew install <formula-name>
```

---

## 🧱 Repository Role

This repository is responsible for storing release assets such as:

```text
.tar.gz archives
compiled binaries
packaged scripts
versioned internal tool bundles
```

It is **not** responsible for:

```text
Homebrew formula definitions
Brewfile configuration
Tap metadata
Developer setup workflows
Package installation instructions beyond artifact usage
```

---

## 🔁 Relationship with Homebrew Tap

The private Homebrew tap references assets from this repository through formula `url` values.

Typical flow:

```text
1. Build internal tool or script
2. Package artifact as .tar.gz
3. Upload artifact to this repository as a GitHub Release asset
4. Update formula url and sha256 in homebrew-internal tap
5. Users run brew update and brew upgrade
```

Example formula reference:

```ruby
url "https://github.com/saharshpoddarorg/homebrew-internal-releases/releases/download/v1.0.0/tool-name.tar.gz"
sha256 "<sha256-checksum>"
```

---

## 🛠️ Maintainer Workflow

Use the following process when publishing a new internal release artifact.

### 1. Build the Artifact

Compile or package the internal tool locally or through CI.

Recommended archive format:

```bash
tar -czf <tool-name>-<version>.tar.gz <tool-name>/
```

Example:

```bash
tar -czf antigravity-cli-1.0.0.tar.gz antigravity-cli/
```

---

### 2. Generate SHA-256 Checksum

Generate a checksum for the release artifact before updating the Homebrew formula.

#### macOS / Linux

```bash
shasum -a 256 <artifact-name>.tar.gz
```

#### Windows PowerShell

```powershell
Get-FileHash <artifact-name>.tar.gz -Algorithm SHA256
```

The generated checksum must be copied into the corresponding formula in the Homebrew tap.

---

### 3. Publish GitHub Release

Create a new GitHub Release and upload the `.tar.gz` artifact.

Recommended tag format:

```text
v<major>.<minor>.<patch>
```

Example:

```text
v1.0.0
```

Recommended artifact naming format:

```text
<tool-name>-<version>.tar.gz
```

Example:

```text
antigravity-cli-1.0.0.tar.gz
```

---

### 4. Update the Homebrew Tap

After publishing the release artifact, update the corresponding formula in:

```text
saharshpoddarorg/homebrew-internal
```

Update both:

```ruby
url "<release-artifact-url>"
sha256 "<generated-sha256-checksum>"
```

Then commit and push the formula change.

---

## ✅ Consumer Usage

End users should not clone or use this repository directly for installation.

Instead, they should tap the primary Homebrew repository:

```bash
brew tap saharshpoddarorg/homebrew-internal
```

Then install the required internal tool:

```bash
brew install <formula-name>
```

To receive updated versions:

```bash
brew update
brew upgrade
```

---

## 📁 Suggested Release Structure

Although this repository primarily uses GitHub Releases, maintainers should keep release assets consistently named.

```text
releases/
├── antigravity-cli-1.0.0.tar.gz
├── antigravity-sdk-1.0.0.tar.gz
└── antigravity-ide-1.0.0.tar.gz
```

> GitHub Releases should be treated as the source of truth for downloadable artifacts.

---

## 🧭 Maintainer Notes

<!--
This repository is artifact-only by design.
Do not add Homebrew formula files here.
Do not commit large binaries directly to the main branch.
Use GitHub Releases for binary distribution.
Keep artifact names versioned and immutable.
Always regenerate sha256 when replacing or republishing assets.
Avoid uploading secrets, credentials, private keys, or environment-specific files.
-->

- Keep release artifacts immutable once published.
- Prefer semantic versioning for release tags.
- Use `.tar.gz` archives for consistency.
- Do not store Homebrew formulas in this repository.
- Do not commit generated binaries directly to the repository tree.
- Always update the paired Homebrew formula after publishing a new release.

---

## ⚡ Quick Reference

```bash
# Tap the primary Homebrew repository
brew tap saharshpoddarorg/homebrew-internal

# Install an internal tool
brew install <formula-name>

# Update local Homebrew metadata
brew update

# Upgrade installed internal tools
brew upgrade
```
