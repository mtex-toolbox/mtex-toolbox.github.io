---
title: 'gbcFMC.evaluate'
sidebar: function_reference_sidebar
permalink: gbcFMC.evaluate_py.html
folder: function_reference
toc: false
search: exclude
lang: python
status: Reference
---
{% raw %}
A method of [gbcFMC](gbcFMC_index_py.html).

1 for every pair of pixels i, j that FMC puts into one cluster, 0 otherwise, each indexed phase
clustered on its own over the pixels its pairs reach; the pairs within a not indexed phase are
always connected

## Syntax

<div class="mx-form" markdown="1">

```python
gbcFMC.evaluate(self, ebsd, i, j)
```

</div>

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/criteria/fmc.py#L92">source</a></font>
{% endraw %}
