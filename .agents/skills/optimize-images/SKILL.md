---
name: optimize-images
description: "Optimize images in a project using sharp library. Converts PNG to JPG/WebP, compresses, strips metadata, and updates markdown references. Use when user asks to optimize, compress, shrink, or reduce image sizes."
metadata:
  version: "0.1.0"
---

# Image Optimization Skill

Optimize images in the project using the `sharp` library. Automatically converts uncompressed PNGs to optimized JPGs, compresses existing images, strips metadata, and updates markdown references.

## Prerequisites

Check that `sharp` is installed:

```bash
node -e "require('sharp')"
```

If not installed, ask the user to run:

```bash
npm install sharp
```

## Workflow

### 1. Scan for images

Find all images in the target directory:

```bash
find <directory> -type f \( -name "*.png" -o -name "*.jpg" -o -name "*.jpeg" -o -name "*.webp" \) -exec ls -lh {} \; | sort -k5 -h -r
```

### 2. Identify candidates

- **PNG files** → convert to JPG (usually 60-70% size reduction)
- **Large JPG files** (>50 KB) → re-compress with quality 85
- **All images** → strip metadata

### 3. Optimize each image

Use sharp to optimize. For PNGs, convert to JPG:

```bash
node -e "
const sharp = require('sharp');
const fs = require('fs');

const input = '<input-path>';
const output = '<output-path>';

sharp(input)
  .jpeg({ quality: 85, progressive: true })
  .toFile(output)
  .then(info => {
    const originalSize = fs.statSync(input).size;
    const optimizedSize = info.size;
    const savings = ((1 - optimizedSize / originalSize) * 100).toFixed(1);
    console.log('Original:  ' + (originalSize / 1024).toFixed(1) + ' KB');
    console.log('Optimized: ' + (optimizedSize / 1024).toFixed(1) + ' KB');
    console.log('Savings:   ' + savings + '%');
  })
  .catch(err => console.error(err));
"
```

For existing JPGs, re-compress:

```bash
node -e "
const sharp = require('sharp');
const fs = require('fs');

const input = '<input-path>';
const output = '<temp-path>';

sharp(input)
  .jpeg({ quality: 85, progressive: true, mozjpeg: true })
  .toFile(output)
  .then(info => {
    const originalSize = fs.statSync(input).size;
    const optimizedSize = info.size;
    const savings = ((1 - optimizedSize / originalSize) * 100).toFixed(1);
    console.log('Original:  ' + (originalSize / 1024).toFixed(1) + ' KB');
    console.log('Optimized: ' + (optimizedSize / 1024).toFixed(1) + ' KB');
    console.log('Savings:   ' + savings + '%');
    fs.renameSync(output, input);
  })
  .catch(err => console.error(err));
"
```

### 4. Handle naming conflicts

If the optimized file would overwrite an existing file:

1. Rename the optimized file with a suffix (e.g., `-optimized`, `-hd`, `-compressed`)
2. Update markdown references to point to the new filename
3. Remove the original uncompressed file

### 5. Update markdown references

Find and update image references in markdown files:

```bash
grep -rn "![](.*\.png)" <directory>
```

Edit markdown files to reference the new optimized filenames.

### 6. Clean up

Remove original uncompressed files:

```bash
rm <original-png-file>
```

## Best Practices

- **Quality 85** is a good balance between quality and file size
- **Progressive JPG** loads gradually, better UX
- **Always backup** before overwriting files
- **Test the build** after optimization to ensure images render correctly
- **Strip metadata** to reduce file size further (sharp does this by default)

## Example Output

```
Optimizing images in workspace/microservices_patterns/

Found 5 images:
  microservice-architecture-pattern-language.png  350.1 KB  ← PNG, convert
  microservice-architecture-pattern-language.jpg  74.0 KB
  microservice-architecture-pattern-language-3.jpg  9.0 KB
  pattern-language.jpg  26.7 KB
  logo.png  38.7 KB

Processing:
  microservice-architecture-pattern-language.png
    → microservice-architecture-pattern-language-hd.jpg
    Original:  350.1 KB
    Optimized: 125.3 KB
    Savings:   64.2%

  microservice-architecture-pattern-language.jpg
    Re-compressed (in-place)
    Original:  74.0 KB
    Optimized: 68.2 KB
    Savings:   7.8%

  pattern-language.jpg
    Re-compressed (in-place)
    Original:  26.7 KB
    Optimized: 24.1 KB
    Savings:   9.7%

Summary:
  Total before: 499.5 KB
  Total after:  326.3 KB
  Total savings: 34.7%
```
