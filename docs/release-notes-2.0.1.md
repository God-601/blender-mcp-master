# Blender MCP Master 2.0.1

Version 2.0.1 is a maintenance release for mesh-optimization boundary
preservation and npm dependency security.

## Changes

- Balanced limited dissolve now delimits material, seam, sharp, UV and normal
  boundaries. Unmarked coplanar edges can still dissolve.
- Regression tests cover authored boundaries, source-mesh preservation and
  refusal to optimize an armature-modified mesh.
- Updated transitive npm dependencies to patched versions.

## Install

Download `blender-mcp-master-2.0.1.zip` and `SHA256SUMS.txt` from the
[GitHub release](https://github.com/God-601/blender-mcp-master/releases/tag/v2.0.1).
Verify the ZIP checksum before extracting it. Install the inner
`blender-mcp-master` folder into the agent's skills directory. See the
[quickstart](QUICKSTART.md) for Windows and Skills CLI instructions.

The optional read-only MCP resource server can be used from the same tag:

```sh
npx -y "github:God-601/blender-mcp-master#v2.0.1"
```

## Verification and limits

The release is gated on successful static, Blender runtime, npm package,
release-readiness and Godot import workflows for the exact release commit. The
regression protects authored boundaries during limited dissolve; it does not
change merge-by-distance behavior.

This patch does not complete the planned 2.2 cases for bevelled mechanical
assets, stylized silhouettes, rendered appearance, or pose-based deformation
review. Those acceptance checks remain open and are not implied by this
release. GitHub is the distribution channel; the optional npm MCP package is
not published by this release.
