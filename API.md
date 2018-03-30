# API usage
## You just need to import the jar file to your own project and write the following

1. `OcrCore ocr = new OcrCore();`
2. `BufferedImage bi = new File('file.jpg');`
2. `String s = ocr.process_image(bi);`