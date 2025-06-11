### Input multiple images

blockSize: `10`

| img 1 | img 2 | img 3 |
|:-------:|:---------------:|:---------------:|
| ![](https://github.com/user-attachments/assets/4901333f-dae9-4a5e-8798-c09e74cf34bb) | ![](https://github.com/user-attachments/assets/f4341ffa-fa8b-4c61-a7db-3cd09d74c988) | ![](https://github.com/user-attachments/assets/4c77756d-d649-4464-98f4-34fa2b00fb92) |

manifest.json:

```json
{
  "id": "a4eb1ad9-1278-40f1-936f-066859296cea",
  "version": "0.6.0",
  "timestamp": "2025-06-11T07:57:33.493Z",
  "config": {
    "blockSize": 8,
    "prefix": "img",
    "seed": 736054
  },
  "images": [
    {
      "w": 500,
      "h": 500,
      "c": 4,
      "x": 63,
      "y": 63
    },
    {
      "w": 400,
      "h": 600,
      "c": 4,
      "x": 50,
      "y": 75
    },
    {
      "w": 600,
      "h": 400,
      "c": 4,
      "x": 75,
      "y": 50
    }
  ],
  "secure": false
}
```


- [fragmented-images.zip](https://github.com/user-attachments/files/20686700/fragmented-images.zip)
- [fragmented-enc-images.zip](https://github.com/user-attachments/files/20686708/fragmented-enc-images.zip)
  - secretKey is `secret`
