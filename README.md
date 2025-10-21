# react-native-images-to-pdf

[![badge](https://img.shields.io/npm/v/react-native-images-to-pdf.svg?style=flat-square)](https://www.npmjs.com/package/react-native-images-to-pdf)

Easily generate PDF files from images in React Native.

<table>
  <tr><td><strong>iOS</strong></td><td><strong>Android</strong></td></tr>
  <tr>
    <td><p align="center"><img src="/docs/example-ios.gif" height="500"></p></td>
    <td><p align="center"><img src="/docs/example-android.gif" height="500"></p></td>
  </tr>
</table>

## Installation

```sh
npm install react-native-images-to-pdf
```

or

```sh
yarn add react-native-images-to-pdf
```

### iOS

Run `pod install` in the `ios` directory.

## Usage

### Example using [`react-native-blob-util`](https://github.com/RonRadtke/react-native-blob-util)

```javascript
import { createPdf } from 'react-native-images-to-pdf';
import RNBlobUtil from 'react-native-blob-util';

const options = {
  pages: [
    {
      imagePath: '/path/to/image1.jpg',
      maxWidth: 595,   // A4 width - image will auto-scale to fit
      maxHeight: 842,  // A4 height
      quality: 0.8     // Optional: JPEG compression quality (0.0-1.0)
    },
    {
      imagePath: '/path/to/image2.jpg',
      maxWidth: 595,
      maxHeight: 842,
      quality: 0.6 // Lower quality = smaller file size
    }
  ],
  outputPath: `file://${RNBlobUtil.fs.dirs.DocumentDir}/file.pdf`,
};

createPdf(options)
  .then((path) => console.log(`PDF created successfully: ${path}`))
  .catch((error) => console.log(`Failed to create PDF: ${error}`));
```

This example is using [`react-native-blob-util`](https://github.com/RonRadtke/react-native-blob-util) to get a valid `outputPath`, but you can choose any other library to achieve the same functionality.

### Example using [`react-native-document-scanner-plugin`](https://github.com/websitebeaver/react-native-document-scanner-plugin)

```javascript
import { createPdf } from 'react-native-images-to-pdf';
import DocumentScanner from 'react-native-document-scanner-plugin';

DocumentScanner.scanDocument()
  .then(({scannedImages}) => {
    if (!scannedImages?.length) {
      throw new Error('No images scanned');
    }

    return createPdf({
      pages: scannedImages.map(imagePath => ({ imagePath })),
      outputPath: `file:///path/to/output/file.pdf`,
    });
  })
  .then(path => console.log(`PDF created successfully: ${path}`))
  .catch(error => console.log(`Failed to create PDF: ${error}`));
```

## API

### `createPdf(options: CreatePdfOptions) => Promise<string>`

Returns a Promise that resolves to a `string` representing the output path of the generated PDF file.

#### `CreatePdfOptions`

| Property     | Type                    | Description                               |
| ------------ | ----------------------- | ----------------------------------------- |
| `pages`      | `Page[]`                | Pages that should be included in the PDF. |
| `outputPath` | `string`                | The path to the output PDF file.          |

#### Valid `outputPath`

| Usage                              | Description                    | iOS | Android |
| ---------------------------------- | ------------------------------ | --- | ------- |
| `file:///absolute/path/to/xxx.pdf` | Save PDF to local file system. | ✓   | ✓       |

### `Page`

| Property          | Type       | Required | Default      | Description                                                                        |
| ----------------- | ---------- | -------- | ------------ | ---------------------------------------------------------------------------------- |
| `imagePath`       | `string`   | ✓        |              | Path to the image file.                                                            |
| `imageFit`        | `ImageFit` |          | `'none'`     | Image fitting option. Possible values: `'none'`, `'fill'`, `'contain'`, `'cover'`. |
| `width`           | `number`   |          | Image width  | Width of the page in pixels.                                                       |
| `height`          | `number`   |          | Image height | Height of the page in pixels.                                                      |
| `maxWidth`        | `number`   |          |              | Maximum page width. Image will be scaled down to fit if larger (maintains aspect ratio). |
| `maxHeight`       | `number`   |          |              | Maximum page height. Image will be scaled down to fit if larger (maintains aspect ratio). |
| `backgroundColor` | `string`   |          | `'white'`    | Background color of the page.                                                      |
| `quality`         | `number`   |          | `0.8`        | JPEG compression quality (0.0 to 1.0). Lower values = smaller file size. Note: Transparent PNG images use PNG compression instead to preserve transparency. |

#### Valid `imagePath`

| Usage                                | Description                        | iOS | Android |
| ------------------------------------ | ---------------------------------- | --- | ------- |
| `file:///absolute/path/to/image.xxx` | Load image from local file system. | ✓   | ✓       |
| `data:image/xxx;base64,iVBORw...`    | Load image from base64 string.     | ✓   | ✓       |

#### Supported Image Formats

All common image formats are supported: **JPEG, PNG, GIF, WebP**, etc.

**Note on PNG Transparency:**
- **Transparent PNG images** automatically use PNG compression to preserve transparency
- **Non-transparent images** (including non-transparent PNGs) use JPEG compression for better size reduction
- The `quality` parameter only affects JPEG compression (non-transparent images)

**Auto-scaling with `maxWidth` and `maxHeight`:**
If you don't specify `width` and `height`, but provide `maxWidth` and/or `maxHeight`, the image will automatically scale down to fit within those bounds while maintaining its aspect ratio. This creates a PDF page sized exactly to the image (no white borders), but ensures it doesn't exceed your maximum dimensions.

```javascript
// Example: Image is 3000x4000, but you want max A4 size
{
  imagePath: '/path/to/large-image.jpg',
  maxWidth: 595,   // A4 width
  maxHeight: 842,  // A4 height
  // Result: PDF page will be ~631x842 (scaled to fit A4, no white borders)
}

// Example: Small image stays original size
{
  imagePath: '/path/to/small-image.jpg',
  maxWidth: 595,
  maxHeight: 842,
  // If image is 400x600, PDF page will be 400x600 (unchanged)
}
```

## Example

Check the `example` folder for a usage demo.

## Contributing

See the [contributing guide](CONTRIBUTING.md) to learn how to contribute to the repository and the development workflow.

## License

MIT

---

Made with [create-react-native-library](https://github.com/callstack/react-native-builder-bob)
