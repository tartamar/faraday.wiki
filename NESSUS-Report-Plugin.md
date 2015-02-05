# Intro
Este plugin permite importar los scannings realizados por la herramienta Tenable Nessus Vulnerability Scanner al Workspace de Faraday

# Nessus

Tomamos el Scan de Nessus que queremos importar a Faraday y lo exportamos en formato XML a nuestro path de Faraday

![](https://raw.github.com/wiki/tartamar/faraday/images/faraday_nessus_plugin1.png)
![Nessus Report](https://raw.github.com/wiki/tartamar/faraday/images/faraday_nessus_plugin1.png)

Para dejar el reporte en nuestro path de Faraday se debe copiar el archivo descardado al siguiente PATH

_HOME/.faraday/report/myworkspace/_

Faraday procesara el output y cargara las vulnerabilidades dentro del Workspace de Faraday

![](https://github.com/tartamar/faraday/wiki/images/faraday_nessus_plugin2.png)
