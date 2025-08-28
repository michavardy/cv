# start an image server 
python -m http.server

# run ipconfig, 
change the image path to proper local ip

# start gotenberg server
 docker run --rm -p "3000:3000" gotenberg/gotenberg:8

# curl gotenberg server to generate pdf
cd src/reports
curl --request POST http://localhost:3000/forms/chromium/convert/html --form files=@index.html -o cv7.pdf

## Notes:
- html must be called index.html
- images can be referenced by local host ip where its being hosted
```html
 <img src="http://10.100.102.3:8000/above_below/charter_stats_above_below.svg">

curl --request POST http://localhost:3000/forms/chromium/convert/html \
  --form files=@index.html \
  --form marginTop=0 \
  --form marginBottom=0 \
  --form marginLeft=0 \
  --form marginRight=0 \
  --form preferCssPageSize=true \
  --form printBackground=true \
  --form scale=1.0 \
  --form paperWidth=210 \
  --form paperHeight=297 \
  --form marginUnit=mm \
  -o cover.pdf


  $ curl --request POST http://localhost:3000/forms/chromium/convert/html   --form files=@index.html   --form marginTop=0   --form marginBottom=0   --form marginLeft=0   --form marginRight=0   --form preferCssPageSize=true   --form printBackground=true   --form scale=1.0   --form paperWidth=210   --form paperHeight=297   --form marginUnit=mm   -o cv7.pdf