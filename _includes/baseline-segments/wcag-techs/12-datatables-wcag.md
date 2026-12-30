### WCAG 2.2 Techniques

The following sufficient techniques and/or common failures were considered when developing this test procedure for this baseline requirement:

<ul class="wcag-techniques">
	<li><a href="https://www.w3.org/WAI/WCAG22/Techniques/failures/F46">F46: Failure of Success Criterion 1.3.1 due to using th elements, caption elements, or non-empty summary attributes in layout tables</a></li>
	<li><a href="https://www.w3.org/WAI/WCAG22/Techniques/failures/F49">F49: Failure of Success Criterion 1.3.2 due to using an HTML layout table that does not make sense when linearized</a></li>
	<li><a href="https://www.w3.org/WAI/WCAG22/Techniques/html/H43">H43: Using id and headers attributes to associate data cells with header cells in data tables</a></li>
	<li><a href="https://www.w3.org/WAI/WCAG22/Techniques/html/H51">H51: Using table markup to present tabular information</a></li>
	<li><a href="https://www.w3.org/WAI/WCAG22/Techniques/html/H63">H63: Using the scope attribute to associate header cells and data cells in data tables</a></li>
	{% if page.source == "Doc" %}
	<li><a href="https://www.w3.org/WAI/WCAG22/Techniques/pdf/PDF6">PDF6: Using table elements for table markup in PDF Documents</a></li>
	<li><a href="https://www.w3.org/WAI/WCAG22/Techniques/pdf/PDF20">PDF20: Using Adobe Acrobat Pro\'s Table Editor to repair mistagged tables</a></li>
	{% endif %}
</ul>
