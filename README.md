# orbita-digital-developer-guidelines

Materiais da **Órbita Digital**: identidade visual, posts para Instagram e vídeo de apresentação.

| Pasta | Conteúdo |
|---|---|
| `01-logo-e-identidade-visual` | Logos, símbolo, foto de perfil e guia da marca (`transparentes/` tem as versões sem fundo) |
| `02-apresentacao` a `05-valores` | Posts em 1080x1080 e 1080x1350 |
| `06-video-apresentacao` | Vídeo vertical (v2 com voz sintética, v3 com voz recriada por IA), capa e projeto editável |

## Editar o vídeo

O projeto está em `06-video-apresentacao/projeto`. A tabela `SYNC`, em `index.html`, liga a animação aos tempos da narração.

Para gerar o MP4 (requer Node.js, FFmpeg e Chrome):

```bash
npx hyperframes@0.10.75 render 06-video-apresentacao/projeto --fps 30 --output video.mp4
```
