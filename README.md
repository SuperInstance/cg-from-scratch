# cg-from-scratch

Computer graphics, from scratch. Rays to pixels.

A Rust library covering the core of computer graphics — 2D/3D transforms, projection, rasterization, ray tracing, shading models, Bézier curves, and colour science. Built on `nalgebra`, fully tested, zero unsafe.

## Modules

| Module | What it covers |
|---|---|
| `color` | RGB ↔ HSV conversion, channel arithmetic, clamping, lerp |
| `transform` | 2D & 3D translation, rotation, scale via homogeneous matrices |
| `projection` | Perspective, orthographic, and look-at view matrices |
| `rasterize` | Bresenham line drawing, scanline triangle fill, `Framebuffer` |
| `shading` | Flat / Gouraud / Phong illumination, barycentric coordinates |
| `ray` | Ray–sphere and ray–plane intersection with hit normals |
| `bezier` | Quadratic, cubic, and bicubic Bézier curves & surfaces |
| `scene` | Render state-space graphs with interactions to a framebuffer |

## Install

```toml
[dependencies]
cg-from-scratch = "0.1"
```

## Quick Start

```rust
use cg_from_scratch::prelude::*;

// Transforms
let m = translate_3d(1.0, 2.0, 3.0);
let moved = transform_point_3d(&m, &Vector3::new(0.0, 0.0, 0.0));

// Projection
let proj = perspective(std::f64::consts::FRAC_PI_4, 16.0 / 9.0, 0.1, 100.0);
let view = look_at(
    &Vector3::new(0.0, 0.0, 5.0),
    &Vector3::new(0.0, 0.0, 0.0),
    &Vector3::new(0.0, 1.0, 0.0),
);

// Ray tracing
let ray = Ray::new(Vector3::new(0.0, 0.0, -5.0), Vector3::new(0.0, 0.0, 1.0));
let sphere = Sphere { center: Vector3::zeros(), radius: 1.0 };
if let Some(hit) = ray_sphere_intersect(&ray, &sphere) {
    println!("Hit at t={}", hit.t);
}

// Rasterization
let mut fb = Framebuffer::new(640, 480);
fb.draw_line(0, 0, 100, 200, 0xFFFFFF);

// Bézier curves
let mid = bezier_cubic(0.5, &p0, &p1, &p2, &p3);
```

## Testing

```bash
cargo test
```

## License

MIT OR Apache-2.0
