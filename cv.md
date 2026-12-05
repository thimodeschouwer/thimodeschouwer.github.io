---
layout: homepage
hide_avatar: true
---

<div class="cv-viewer">
  <div class="cv-toolbar">
    <a class="cv-btn cv-btn-plain" href="./"><i class="fas fa-arrow-left"></i> Back</a>
    <a class="cv-btn" href="{{ site.cv_link }}" download><i class="fas fa-download"></i> Download PDF</a>
  </div>

  <iframe id="cv-frame" class="cv-frame" src="{{ site.cv_link }}#view=FitH" title="CV of {{ site.title }}"></iframe>

  <p id="cv-fallback" class="cv-fallback" hidden>
    Your browser can't show the CV here. Use <a href="{{ site.cv_link }}" download>Download PDF</a> above to read it.
  </p>
</div>

<script>
  // Phones (e.g. Chrome on Android) have no built-in PDF viewer: show a message instead of an empty box.
  if (navigator.pdfViewerEnabled === false) {
    document.getElementById('cv-frame').hidden = true;
    document.getElementById('cv-fallback').hidden = false;
  }
</script>
