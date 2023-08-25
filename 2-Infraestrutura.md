### Problema
Ocorreu o seguinte erro no servidor do render.com

```
Aug 23 03:40:22 PM  MiniMagick::Error (`convert /tmp/mini_magick20230823-72-rx4fcj.svg[0] /tmp/mini_magick20230823-72-x5c8xt.png` failed with status: 1 and error:
Aug 23 03:40:22 PM  convert-im6.q16: unable to read font `helvetica' @ error/annotate.c/RenderFreetype/1338.
Aug 23 03:40:22 PM  convert-im6.q16: non-conforming drawing primitive definition `text' @ error/draw.c/RenderMVGContent/4301
```
### Solução
#### Servidor
Instalado as dependências
- libfreetype6-dev 
- gsfonts 
- libmagickwand-dev 
- imagemagick