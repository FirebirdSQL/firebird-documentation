How to generate chunked output
------------------------------

1. Download and unzip latest docbook-xsltng from https://codeberg.org/DocBook/xslTNG/releases \
   When a new release is used, check if `css/firebird.css`, `css/firebird-toc.css` and 
   `js/firebird-persistent-toc.js` in `src/theme/dockbook5` need to be changed (e.g. by 
   diff-ing the files they are based on in the previous and current version).
   1. Regenerate the `.min.css` files (e.g. using DuckDuckGo, or your favourite minifier)
2. Go to the docker directory and run
   ```
   podman build -t docbook-xslt .
   ```
   or
   ```
   docker build -t docbook-xslt .
   ```
3. Generate Docbook from Asciidoc (e.g. for Firebird 4.0 Language Reference):
   ```
   ./gradlew asciidocDocbook --baseName=refdocs --docId=fblangref40
   ```
4. Generate chunked HTML from Docbook: (note: trial & error, work in progress; Bash syntax)
   See next point (5) for PowerShell + docker syntax.

   When using Docker instead of Podman, the syntax is nearly identical, except remove
   the `:U` after `-v ./build/docs/chunk:/output`. The `:U` option is needed for rootless
   Podman to make sure the current user is assigned as the owner, so that Gradle's clean
   can do its work.

   Firebird 6.0 Language Reference
   ```
   podman run --rm \
    -v ./build/docs/chunk:/output:U \
    -v ./build/docs/asciidoc/docbook:/input \
    --security-opt label=disable \
    docbook-xslt \
    /input/en/refdocs/fblangref60/firebird-60-language-reference.xml \
    chunk-output-base-uri=/output/en/refdocs/fblangref60/ \
    chunk=firebird-60-language-reference.html \
    resource-base-uri=../../../ \
    --resources:/output \
    -- \
    "-xsl:/input/custom.xsl"      
   ``` 

   Firebird 5.0 Language Reference
   ```
   podman run --rm \
    -v ./build/docs/chunk:/output:U \
    -v ./build/docs/asciidoc/docbook:/input \
    --security-opt label=disable \
    docbook-xslt \
    /input/en/refdocs/fblangref50/firebird-50-language-reference.xml \
    chunk-output-base-uri=/output/en/refdocs/fblangref50/ \
    chunk=firebird-50-language-reference.html \
    resource-base-uri=../../../ \
    --resources:/output \
    -- \
    "-xsl:/input/custom.xsl"      
   ```

   Firebird 4.0 Language Reference
   ```
   podman run --rm \
    -v ./build/docs/chunk:/output:U \
    -v ./build/docs/asciidoc/docbook:/input \
    --security-opt label=disable \
    docbook-xslt \
    /input/en/refdocs/fblangref40/firebird-40-language-reference.xml \
    chunk-output-base-uri=/output/en/refdocs/fblangref40/ \
    chunk=firebird-40-language-reference.html \
    resource-base-uri=../../../ \
    --resources:/output \
    -- \
    "-xsl:/input/custom.xsl"      
   ```

   Firebird 3.0 Language Reference
   ```
   podman run --rm \
    -v ./build/docs/chunk:/output:U \
    -v ./build/docs/asciidoc/docbook:/input \
    --security-opt label=disable \
    docbook-xslt \
    /input/en/refdocs/fblangref30/firebird-30-language-reference.xml \
    chunk-output-base-uri=/output/en/refdocs/fblangref30/ \
    chunk=firebird-30-language-reference.html \
    resource-base-uri=../../../ \
    --resources:/output \
    -- \
    "-xsl:/input/custom.xsl"      
   ```

   Firebird 2.5 Language Reference
   ```
   podman run --rm \
    -v ./build/docs/chunk:/output:U \
    -v ./build/docs/asciidoc/docbook:/input \
    --security-opt label=disable \
    docbook-xslt \
    /input/en/refdocs/fblangref25/firebird-25-language-reference.xml \
    chunk-output-base-uri=/output/en/refdocs/fblangref25/ \
    chunk=firebird-25-language-reference.html \
    resource-base-uri=../../../ \
    --resources:/output \
    -- \
    "-xsl:/input/custom.xsl"      
   ```

   Firebird Configuration Reference
   ```
   podman run --rm \
    -v ./build/docs/chunk:/output:U \
    -v ./build/docs/asciidoc/docbook:/input \
    --security-opt label=disable \
    docbook-xslt \
    /input/en/refdocs/fbconf/firebird-configuration-reference.xml \
    chunk-output-base-uri=/output/en/refdocs/fbconf/ \
    chunk=firebird-configuration-reference.html \
    resource-base-uri=../../../ \
    --resources:/output \
    -- \
    "-xsl:/input/custom.xsl"
   ```
   
5. Same but PowerShell syntax on Windows; paths based on my setup

   Firebird 5.0 Language Reference
   ```
   docker run --rm `
    -v C:\Dev\fb\firebird-documentation\build\docs\chunk:/output `
    -v C:\Dev\fb\firebird-documentation\build\docs\asciidoc\docbook:/input `
    docbook-xslt `
    /input/en/refdocs/fblangref50/firebird-50-language-reference.xml `
    chunk-output-base-uri=/output/en/refdocs/fblangref50/ `
    chunk=firebird-50-language-reference.html `
    resource-base-uri=../../../ `
    --resources:/output `
    -- `
    "-xsl:/input/custom.xsl"      
   ``` 

   Firebird 4.0 Language Reference
   ```
   docker run --rm `
    -v C:\Dev\fb\firebird-documentation\build\docs\chunk:/output `
    -v C:\Dev\fb\firebird-documentation\build\docs\asciidoc\docbook:/input `
    docbook-xslt `
    /input/en/refdocs/fblangref40/firebird-40-language-reference.xml `
    chunk-output-base-uri=/output/en/refdocs/fblangref40/ `
    chunk=firebird-40-language-reference.html `
    resource-base-uri=../../../ `
    --resources:/output `
    -- `
    "-xsl:/input/custom.xsl"      
   ```
   
   Firebird 3.0 Language Reference
   ```
   docker run --rm `
    -v C:\Dev\fb\firebird-documentation\build\docs\chunk:/output `
    -v C:\Dev\fb\firebird-documentation\build\docs\asciidoc\docbook:/input `
    docbook-xslt `
    /input/en/refdocs/fblangref30/firebird-30-language-reference.xml `
    chunk-output-base-uri=/output/en/refdocs/fblangref30/ `
    chunk=firebird-30-language-reference.html `
    resource-base-uri=../../../ `
    --resources:/output `
    -- `
    "-xsl:/input/custom.xsl"      
   ```

   Firebird 2.5 Language Reference
   ```
   docker run --rm `
    -v C:\Dev\fb\firebird-documentation\build\docs\chunk:/output `
    -v C:\Dev\fb\firebird-documentation\build\docs\asciidoc\docbook:/input `
    docbook-xslt `
    /input/en/refdocs/fblangref25/firebird-25-language-reference.xml `
    chunk-output-base-uri=/output/en/refdocs/fblangref25/ `
    chunk=firebird-25-language-reference.html `
    resource-base-uri=../../../ `
    --resources:/output `
    -- `
    "-xsl:/input/custom.xsl"      
   ```
   
   Firebird Configuration Reference
   ```
   docker run --rm `
    -v C:\Dev\fb\firebird-documentation\build\docs\chunk:/output `
    -v C:\Dev\fb\firebird-documentation\build\docs\asciidoc\docbook:/input `
    docbook-xslt `
    /input/en/refdocs/fbconf/firebird-configuration-reference.xml `
    chunk-output-base-uri=/output/en/refdocs/fbconf/ `
    chunk=firebird-configuration-reference.html `
    resource-base-uri=../../../ `
    --resources:/output `
    -- `
    "-xsl:/input/custom.xsl"      
   ```