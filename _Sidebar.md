<script src="https://cdn.jsdelivr.net/npm/showdown/dist/showdown.min.js"></script>
<script>
    const converter = new showdown.Converter();
    const markdownContent = `# Your Markdown Content\n\nSome text here...`;
    document.getElementById('markdown-section').innerHTML = converter.makeHtml(markdownContent);
</script>
