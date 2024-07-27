<!DOCTYPE html>
<html>
<head>
    <title>PDF.js Viewer Example</title>
    <script src="https://github.com/TheRealHezma/Group-project/blob/main/Splash%20Page.pdf"></script>
</head>
<body>

<div id="pdf-viewer"></div>

<script>
var url = "https://github.com/TheRealHezma/Group-project/blob/main/Splash%20Page.pdf";

pdfjsLib.getDocument(url).promise.then(function(pdfDoc_) {
    var pdfDoc = pdfDoc_;
    var pageNumber = 1;
    pdfDoc.getPage(pageNumber).then(function(page) {
        var scale = 1.5;
        var viewport = page.getViewport({scale: scale});

        var canvas = document.getElementById('the-canvas');
        var context = canvas.getContext('2d');
        canvas.height = viewport.height;
        canvas.width = viewport.width;

        var renderContext = {
            canvasContext: context,
            viewport: viewport
        };
        var renderTask = page.render(renderContext);
        renderTask.promise.then(function () {
            console.log('Page rendered');
        });
    });
});
</script>

</body>
</html>