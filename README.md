# LicketySplit guest viewer

Static, read-only viewer for LicketySplit guest links. The snapshot is AES-256-GCM encrypted and lives entirely in the URL `#fragment`, which browsers never send to the server. Decryption happens in the browser; this page makes no network requests (`connect-src 'none'`).
