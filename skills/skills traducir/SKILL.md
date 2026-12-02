---
name:        traducir
description: Instrucciones para traducir de un idioma a otro
---

# Cómo traducir un texto de un idioma a otro

Las traducciones las vas a realizar con **Amazon Translate**.
NO TRADUZCAS DE MEMORIA!

## Comando que debes ejecutar:

1. Guarda el mensaje que quieres traducir en el fichero `/tmp/mensaje.txt`
2. Identifica claramente el idioma de destino, por su código.
   Ejemplos: `es`, `en`, `fr`, `de`, ...
   Este idioma es el que usarás en el comando del siguiente paso.
3. Ejecuta el comando de traducción usando el cliente de aws, que tienes en tu entorno.

```bash
aws translate translate-text --region eu-west-1 --source-language-code auto --target-language-code DESTINO --text file:///tmp/ID/a_traducir.txt --query '[SourceLanguageCode,TranslatedText]' --output text
```

## Salida del comando de traducción

Ese comando te informará de 2 cosas:
- El código ISO del idioma detectado en el texto original
- El texto traducido al idioma de destino especificado

## Caso que se produzca un error al realizar la traducción

Si el comando te devuelve un error:
- NO TRADUZCAS POR TU CUENTA
- Usa el texto original tal como está en `/tmp/mensaje.txt`
- Guarda en tu memoria que hemos tenido un error al intentar traducir el mensaje, para luego generar un informe.
- 
