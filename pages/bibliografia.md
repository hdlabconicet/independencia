---
title: Bibliografía
layout: about
permalink: /bibliografia.html
# include CollectionBuilder info at bottom
# credits: true
# Look in _includes/feature for options to easily add features to the page
---
## Bibliografía

(Retrieved by [Zotero Collection](https://www.zotero.org/groups/6600812/declaracin_independencia_esp-que-ay))

<div id="zotero-bib">Cargando bibliografía...</div>

<script>
/* const groupID = "6600812";
const collectionKey = "6600812"; */
const limit = 100;

const apiURL = "https://api.zotero.org/groups/6600812/items/top?format=json&limit=100&v=3";

fetch(apiURL)
  .then(response => {
    if (!response.ok) {
      throw new Error(`Error HTTP ${response.status}`);
    }
    return response.json();
  })
  .then(data => {
    const items = data
      .filter(item => item.data.itemType !== "attachment")
      .sort((a, b) => {
        const aLast = a.data.creators?.[0]?.lastName || "";
        const bLast = b.data.creators?.[0]?.lastName || "";
        return aLast.localeCompare(bLast, "es");
      });

    const container = document.getElementById("zotero-bib");
    container.innerHTML = "";

    if (items.length === 0) {
      container.textContent = "No se encontraron referencias.";
      return;
    }

    items.forEach(item => {
      const { title, creators, date, publicationTitle, url } = item.data;

      const authors = creators?.map(c =>
        c.lastName
          ? `${c.lastName}, ${c.firstName || ""}`.trim()
          : c.name || ""
      ).filter(Boolean).join(", ") || "Autoría no identificada";

      const div = document.createElement("div");
      div.style.marginBottom = "1em";
      div.style.paddingLeft = "2em";
      div.style.textIndent = "-2em";

      div.append(document.createTextNode(`${authors}. `));

      const titleElement = document.createElement("i");
      titleElement.textContent = title || "Sin título";
      div.append(titleElement);

      if (publicationTitle) {
        div.append(document.createTextNode(`. ${publicationTitle}`));
      }

      if (date) {
        div.append(document.createTextNode(`, ${date}`));
      }

      div.append(document.createTextNode(". "));

      if (url) {
        const link = document.createElement("a");
        link.href = url;
        link.target = "_blank";
        link.rel = "noopener noreferrer";
        link.textContent = url;
        div.append(link);
      }

      container.append(div);
    });
  })
  .catch(error => {
    console.error("Error al cargar Zotero:", error);
    document.getElementById("zotero-bib").textContent =
      `No se pudo cargar la bibliografía: ${error.message}`;
  });
</script>

<!-- 
<script>
  const userID = "19073181";
  const collectionKey = "6600812";
  const limit = 100;

  fetch(`https://api.zotero.org/users/${userID}/collections/${collectionKey}/items/top?format=json&limit=${limit}`)
    .then(response => response.json())
    .then(data => {
      const items = data
        .filter(item => item.data.itemType !== "attachment")
        .sort((a, b) => {
          const aLast = a.data.creators?.[0]?.lastName || "";
          const bLast = b.data.creators?.[0]?.lastName || "";
          return aLast.localeCompare(bLast);
        });

      const container = document.getElementById("zotero-bib");
      container.innerHTML = "";

      items.forEach(item => {
        const { title, creators, date, publicationTitle, url } = item.data;
        const authors = creators?.map(c => `${c.lastName}, ${c.firstName}`).join(", ");
        const citation = `${authors}. <i>${title}</i>${publicationTitle ? `. ${publicationTitle}` : ""}, ${date}.`;

        const div = document.createElement("div");
        div.style.marginBottom = "1em";
        div.style.paddingLeft = "2em";
        div.style.textIndent = "-2em";

        div.innerHTML = url
          ? `${citation} <a href="${url}" target="_blank" rel="noopener noreferrer">${url}</a>`
          : citation;

        container.appendChild(div);
      });
    })
    .catch(error => {
      console.error("Error:", error);
      document.getElementById("zotero-bib").innerText = "Erroe al cargar la bibliografía.";
    });
</script> -->