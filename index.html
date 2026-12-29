(function initAdmin() {
  const categories = NoirStorage.adapter.getCategories();
  const catSelect = document.getElementById("categorySelect");

  function renderCategoryOptions() {
    const list = NoirStorage.adapter.getCategories();
    catSelect.innerHTML = list.map((c) => `<option value="${c.id}">${c.ar} / ${c.en}</option>`).join("");
  }

  function renderTable() {
    const products = NoirStorage.adapter.getProducts();
    const tbody = document.getElementById("adminProductsBody");
    tbody.innerHTML = products
      .map(
        (p) => `
        <tr>
          <td>${p.nameAr}</td>
          <td>${p.category}</td>
          <td>${NoirStorage.formatEGP(p.priceEGP, "ar")}</td>
          <td>${p.stock}</td>
          <td style="display:flex;gap:0.4rem">
            <button class="btn btn-sm" onclick="editProduct('${p.id}')">تعديل</button>
            <button class="btn btn-sm" onclick="deleteProduct('${p.id}')">حذف</button>
          </td>
        </tr>
      `
      )
      .join("");
  }

  window.editProduct = function (id) {
    const p = NoirStorage.adapter.getProducts().find((x) => x.id === id);
    if (!p) return;
    document.getElementById("prodId").value = p.id;
    document.getElementById("nameAr").value = p.nameAr;
    document.getElementById("nameEn").value = p.nameEn;
    document.getElementById("categorySelect").value = p.category;
    document.getElementById("priceEGP").value = p.priceEGP;
    document.getElementById("stock").value = p.stock;
    document.getElementById("offerPercent").value = p.offerPercent || 0;
    document.getElementById("colors").value = (p.colors || []).join(", ");
    document.getElementById("sizes").value = (p.sizes || []).join(", ");
    document.getElementById("descAr").value = p.descAr || "";
    document.getElementById("featured").checked = Boolean(p.featured);
    document.getElementById("bestSeller").checked = Boolean(p.bestSeller);
    window.scrollTo({ top: 0, behavior: "smooth" });
  };

  window.deleteProduct = async function (id) {
    const products = NoirStorage.adapter.getProducts();
    const target = products.find((p) => p.id === id);
    if (target?.mediaIds) await Promise.all(target.mediaIds.map((m) => NoirMediaDB.remove(m)));
    if (target?.videoMediaId) await NoirMediaDB.remove(target.videoMediaId);
    NoirStorage.adapter.saveProducts(products.filter((p) => p.id !== id));
    renderTable();
    showToast("تم حذف المنتج");
  };

  document.getElementById("productForm").addEventListener("submit", async (e) => {
    e.preventDefault();
    const products = NoirStorage.adapter.getProducts();
    const existingId = document.getElementById("prodId").value;
    const id = existingId || `noir-${Date.now()}`;
    const prev = products.find((p) => p.id === existingId);

    const mediaIds = [...(prev?.mediaIds || [])];
    const imageFiles = Array.from(document.getElementById("imageFiles").files || []);
    for (const file of imageFiles) {
      const mId = `${id}-img-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`;
      await NoirMediaDB.saveBlob(mId, file, file.type);
      mediaIds.push(mId);
    }

    let videoMediaId = prev?.videoMediaId || "";
    const videoFile = document.getElementById("videoFile").files?.[0];
    if (videoFile) {
      videoMediaId = `${id}-vid-${Date.now()}`;
      await NoirMediaDB.saveBlob(videoMediaId, videoFile, videoFile.type);
    }

    const record = {
      id,
      nameAr: document.getElementById("nameAr").value.trim(),
      nameEn: document.getElementById("nameEn").value.trim(),
      category: document.getElementById("categorySelect").value,
      priceEGP: Number(document.getElementById("priceEGP").value),
      stock: Number(document.getElementById("stock").value),
      offerPercent: Number(document.getElementById("offerPercent").value || 0),
      colors: document.getElementById("colors").value.split(",").map((s) => s.trim()).filter(Boolean),
      sizes: document.getElementById("sizes").value.split(",").map((s) => s.trim()).filter(Boolean),
      descAr: document.getElementById("descAr").value.trim(),
      descEn: prev?.descEn || document.getElementById("descAr").value.trim(),
      images: prev?.images || [NoirStorage.svgPlaceholder("NOIR ITEM")],
      mediaIds,
      videoUrl: prev?.videoUrl || "",
      videoMediaId,
      featured: document.getElementById("featured").checked,
      bestSeller: document.getElementById("bestSeller").checked,
      isNew: !existingId,
      popularity: prev?.popularity || 80,
      createdAt: prev?.createdAt || Date.now()
    };

    const next = existingId ? products.map((p) => (p.id === existingId ? record : p)) : [record, ...products];
    NoirStorage.adapter.saveProducts(next);
    e.target.reset();
    document.getElementById("prodId").value = "";
    renderTable();
    showToast("تم حفظ المنتج");
  });

  document.getElementById("resetFormBtn").addEventListener("click", () => {
    document.getElementById("productForm").reset();
    document.getElementById("prodId").value = "";
  });

  document.getElementById("categoryForm").addEventListener("submit", (e) => {
    e.preventDefault();
    const list = NoirStorage.adapter.getCategories();
    const ar = document.getElementById("catAr").value.trim();
    const en = document.getElementById("catEn").value.trim();
    list.push({ id: en.toLowerCase().replace(/[^a-z0-9]+/g, "-") + "-" + Date.now().toString().slice(-3), ar, en });
    NoirStorage.adapter.saveCategories(list);
    renderCategoryOptions();
    e.target.reset();
    showToast("تمت إضافة الفئة");
  });

  document.getElementById("bannerForm").addEventListener("submit", (e) => {
    e.preventDefault();
    const titleAr = document.getElementById("bannerTitleAr").value.trim();
    const subtitleAr = document.getElementById("bannerSubAr").value.trim();
    NoirStorage.adapter.saveBanners([
      {
        id: "banner-1",
        titleAr,
        titleEn: titleAr,
        subtitleAr,
        subtitleEn: subtitleAr,
        ctaAr: "استكشف العروض",
        ctaEn: "Explore Offers",
        targetCategory: "all"
      }
    ]);
    e.target.reset();
    showToast("تم تحديث البنر");
  });

  renderCategoryOptions();
  renderTable();
})();
