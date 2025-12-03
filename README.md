<script>
  (function () {
    // 🚀 API i skyen i stedet for localStorage
    const API_URL = "/wp-json/mariesminde/v1/materialer";

    const state = {
      items: [],
      search: "",
      filterCategory: "",
      filterStatus: "",
      sortField: "name",
      sortDirection: "asc",
      selectedBookingItemId: null,
    };

    const form = document.getElementById("item-form");
    const itemIdInput = document.getElementById("item-id");
    const nameInput = document.getElementById("name");
    const categoryInput = document.getElementById("category");
    const locationInput = document.getElementById("location");
    const otherOwnerInput = document.getElementById("otherOwner");
    const quantityInput = document.getElementById("quantity");
    const statusInput = document.getElementById("status");
    const responsibleInput = document.getElementById("responsible");
    const lastCheckedInput = document.getElementById("lastChecked");
    const notesInput = document.getElementById("notes");
    const submitLabel = document.getElementById("submit-label");
    const resetFormBtn = document.getElementById("reset-form");

    const searchInput = document.getElementById("search");
    const filterCategorySelect = document.getElementById("filter-category");
    const filterStatusSelect = document.getElementById("filter-status");
    const itemsBody = document.getElementById("items-body");
    const emptyState = document.getElementById("empty-state");

    const sortIndicators = {
      name: document.getElementById("sort-name"),
      category: document.getElementById("sort-category"),
      location: document.getElementById("sort-location"),
      quantity: document.getElementById("sort-quantity"),
      status: document.getElementById("sort-status"),
      responsible: document.getElementById("sort-responsible"),
      otherOwner: document.getElementById("sort-otherOwner"),
      lastChecked: document.getElementById("sort-lastChecked"),
    };

    const bookingPanel = document.getElementById("booking-panel");
    const bookingTitle = document.getElementById("booking-title");
    const bookingFromInput = document.getElementById("booking-from");
    const bookingToInput = document.getElementById("booking-to");
    const bookingNoteInput = document.getElementById("booking-note");
    const bookingList = document.getElementById("booking-list");
    const bookingAvailability = document.getElementById("booking-availability");
    const addBookingBtn = document.getElementById("add-booking");
    const closeBookingBtn = document.getElementById("close-booking");

    function todayDateString() {
      const d = new Date();
      const year = d.getFullYear();
      const month = String(d.getMonth() + 1).padStart(2, "0");
      const day = String(d.getDate()).padStart(2, "0");
      return `${year}-${month}-${day}`;
    }

    // 🌐 Læs fra skyen
    async function loadItems() {
      try {
        const res = await fetch(API_URL, {
          method: "GET",
          credentials: "include",
        });
        if (!res.ok) throw new Error("API-fejl");
        const data = await res.json();
        const items = Array.isArray(data.items) ? data.items : [];
        state.items = items.map((item) => ({
          ...item,
          bookings: item.bookings || [],
        }));
      } catch (err) {
        console.error("Kunne ikke hente materialer fra skyen:", err);
        state.items = [];
      }
    }

    // 🌐 Gem til skyen
    async function saveItems() {
      try {
        await fetch(API_URL, {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
          },
          credentials: "include", // sender login-cookie med
          body: JSON.stringify({ items: state.items }),
        });
      } catch (err) {
        console.error("Kunne ikke gemme materialer til skyen:", err);
        alert("Kunne ikke gemme til serveren. Tjek om du er logget ind.");
      }
    }

    function clearForm() {
      itemIdInput.value = "";
      form.reset();
      quantityInput.value = 1;
      submitLabel.textContent = "Gem materiale";
    }

    function getStatusClass(status) {
      switch (status) {
        case "Nyt - Aldrig brugt":
        case "Brugt - Som ny":
          return "status-good";
        case "Brugt - God":
          return "status-ok";
        case "Brugt - Nogenlunde":
        case "Brugt - Dårlig (Kræver tilsyn)":
          return "status-repair";
        case "Defekt - Skal repareres":
          return "status-out";
        default:
          return "";
      }
    }

    function formatDate(dateStr) {
      if (!dateStr) return "";
      const [year, month, day] = dateStr.split("-");
      if (!year || !month || !day) return dateStr;
      return `${day}-${month}-${year}`;
    }

    function itemIsBookedToday(item) {
      const today = new Date(todayDateString()).getTime();
      if (!item.bookings || !item.bookings.length) return false;
      return item.bookings.some((b) => {
        if (!b.from || !b.to) return false;
        const from = new Date(b.from).getTime();
        const to = new Date(b.to).getTime();
        return today >= from && today <= to;
      });
    }

    function availabilityChipForItem(item) {
      const busy = itemIsBookedToday(item);
      const span = document.createElement("span");
      span.className =
        "availability-chip " + (busy ? "availability-busy" : "availability-free");

      const dot = document.createElement("span");
      dot.className = "availability-dot";

      const text = document.createElement("span");
      text.textContent = busy ? "Optaget i dag" : "Ledig i dag";

      span.appendChild(dot);
      span.appendChild(text);
      return span;
    }

    function updateSortIndicators() {
      Object.keys(sortIndicators).forEach((key) => {
        const el = sortIndicators[key];
        if (!el) return;
        if (state.sortField === key) {
          el.textContent = state.sortDirection === "asc" ? "↑" : "↓";
        } else {
          el.textContent = "";
        }
      });
    }

    function renderList() {
      const search = state.search.toLowerCase().trim();
      const cat = state.filterCategory;
      const st = state.filterStatus;

      let filtered = state.items.filter((item) => {
        const matchesSearch =
          !search ||
          (item.name || "").toLowerCase().includes(search) ||
          (item.category || "").toLowerCase().includes(search) ||
          (item.location || "").toLowerCase().includes(search) ||
          (item.responsible || "").toLowerCase().includes(search) ||
          (item.otherOwner || "").toLowerCase().includes(search) ||
          (item.notes || "").toLowerCase().includes(search);

        const matchesCat = !cat || item.category === cat;
        const matchesStatus = !st || item.status === st;

        return matchesSearch && matchesCat && matchesStatus;
      });

      filtered.sort((a, b) => {
        const field = state.sortField;
        let valA = a[field];
        let valB = b[field];

        if (field === "quantity") {
          const numA = Number(valA) || 0;
          const numB = Number(valB) || 0;
          return state.sortDirection === "asc" ? numA - numB : numB - numA;
        }

        if (field === "lastChecked") {
          const tA = valA ? new Date(valA).getTime() : 0;
          const tB = valB ? new Date(valB).getTime() : 0;
          return state.sortDirection === "asc" ? tA - tB : tB - tA;
        }

        valA = (valA || "").toString().toLowerCase();
        valB = (valB || "").toString().toLowerCase();

        if (valA < valB) return state.sortDirection === "asc" ? -1 : 1;
        if (valA > valB) return state.sortDirection === "asc" ? 1 : -1;
        return 0;
      });

      itemsBody.innerHTML = "";

      if (!filtered.length) {
        emptyState.style.display = "block";
      } else {
        emptyState.style.display = "none";
      }

      filtered.forEach((item) => {
        const tr = document.createElement("tr");

        const tdName = document.createElement("td");
        tdName.textContent = item.name;

        const tdCategory = document.createElement("td");
        tdCategory.textContent = item.category || "";
        tdCategory.classList.add("muted");

        const tdLocation = document.createElement("td");
        tdLocation.textContent = item.location || "";
        tdLocation.classList.add("muted");

        const tdQuantity = document.createElement("td");
        tdQuantity.textContent = item.quantity ?? "";
        tdQuantity.style.textAlign = "right";

        const tdStatus = document.createElement("td");
        const statusSpan = document.createElement("span");
        statusSpan.className = `status-chip ${getStatusClass(item.status)}`;
        const dot = document.createElement("span");
        dot.className = "status-dot";
        const text = document.createElement("span");
        text.textContent = item.status || "";
        statusSpan.appendChild(dot);
        statusSpan.appendChild(text);
        tdStatus.appendChild(statusSpan);

        const tdAvailability = document.createElement("td");
        tdAvailability.appendChild(availabilityChipForItem(item));

        const tdResponsible = document.createElement("td");
        tdResponsible.textContent = item.responsible || "";
        tdResponsible.classList.add("muted");

        const tdOtherOwner = document.createElement("td");
        tdOtherOwner.textContent = item.otherOwner || "";
        tdOtherOwner.classList.add("muted");

        const tdLastChecked = document.createElement("td");
        tdLastChecked.textContent = formatDate(item.lastChecked);
        tdLastChecked.classList.add("muted");

        const tdActions = document.createElement("td");
        const actionsDiv = document.createElement("div");
        actionsDiv.className = "table-actions";

        const bookBtn = document.createElement("button");
        bookBtn.type = "button";
        bookBtn.className = "btn-icon";
        bookBtn.innerHTML = "📅";
        bookBtn.title = "Booking";
        bookBtn.addEventListener("click", () => openBookingPanel(item.id));

        const editBtn = document.createElement("button");
        editBtn.type = "button";
        editBtn.className = "btn-icon";
        editBtn.innerHTML = "✏️";
        editBtn.title = "Redigér";
        editBtn.addEventListener("click", () => fillFormForEdit(item.id));

        const deleteBtn = document.createElement("button");
        deleteBtn.type = "button";
        deleteBtn.className = "btn-icon danger";
        deleteBtn.innerHTML = "🗑";
        deleteBtn.title = "Slet";
        deleteBtn.addEventListener("click", () => deleteItem(item.id));

        actionsDiv.appendChild(bookBtn);
        actionsDiv.appendChild(editBtn);
        actionsDiv.appendChild(deleteBtn);
        tdActions.appendChild(actionsDiv);

        tr.appendChild(tdName);
        tr.appendChild(tdCategory);
        tr.appendChild(tdLocation);
        tr.appendChild(tdQuantity);
        tr.appendChild(tdStatus);
        tr.appendChild(tdAvailability);
        tr.appendChild(tdResponsible);
        tr.appendChild(tdOtherOwner);
        tr.appendChild(tdLastChecked);
        tr.appendChild(tdActions);

        itemsBody.appendChild(tr);
      });

      updateSortIndicators();

      if (state.selectedBookingItemId) {
        const current = state.items.find(
          (i) => i.id === state.selectedBookingItemId
        );
        if (current) {
          renderBookingPanelContent(current);
        } else {
          closeBookingPanel();
        }
      }
    }

    function fillFormForEdit(id) {
      const item = state.items.find((i) => i.id === id);
      if (!item) return;
      itemIdInput.value = item.id;
      nameInput.value = item.name || "";
      categoryInput.value = item.category || "";
      locationInput.value = item.location || "";
      otherOwnerInput.value = item.otherOwner || "";
      quantityInput.value = item.quantity ?? 1;
      statusInput.value = item.status || "Brugt - God";
      responsibleInput.value = item.responsible || "";
      lastCheckedInput.value = item.lastChecked || "";
      notesInput.value = item.notes || "";
      submitLabel.textContent = "Opdatér materiale";
      nameInput.focus();
    }

    function deleteItem(id) {
      const item = state.items.find((i) => i.id === id);
      const label = item ? `“${item.name}”` : "dette materiale";

      if (!confirm(`Er du sikker på, at du vil slette ${label}?`)) return;

      state.items = state.items.filter((i) => i.id !== id);
      saveItems();
      renderList();

      if (itemIdInput.value === String(id)) {
        clearForm();
      }

      if (state.selectedBookingItemId === id) {
        closeBookingPanel();
      }
    }

    function openBookingPanel(itemId) {
      state.selectedBookingItemId = itemId;
      const item = state.items.find((i) => i.id === itemId);
      if (!item) return;
      bookingPanel.style.display = "block";
      bookingFromInput.value = todayDateString();
      bookingToInput.value = todayDateString();
      bookingNoteInput.value = "";
      renderBookingPanelContent(item);
    }

    function closeBookingPanel() {
      state.selectedBookingItemId = null;
      bookingPanel.style.display = "none";
    }

    function renderBookingPanelContent(item) {
      bookingTitle.textContent = `Booking: ${item.name} (${item.quantity || 1} stk)`;

      bookingAvailability.innerHTML = "";
      bookingAvailability.appendChild(availabilityChipForItem(item));

      bookingList.innerHTML = "";
      const bookings = item.bookings || [];
      if (!bookings.length) {
        const p = document.createElement("p");
        p.className = "helper";
        p.textContent = "Ingen bookinger endnu for dette materiale.";
        bookingList.appendChild(p);
      } else {
        bookings
          .sort((a, b) => new Date(a.from).getTime() - new Date(b.from).getTime())
          .forEach((b, index) => {
            const row = document.createElement("div");
            row.className = "booking-item";

            const left = document.createElement("div");
            const dates = document.createElement("div");
            dates.className = "booking-dates";
            dates.textContent = `${formatDate(b.from)} → ${formatDate(b.to)}`;

            const note = document.createElement("div");
            note.className = "booking-note";
            note.textContent = b.note || "";

            left.appendChild(dates);
            left.appendChild(note);

            const right = document.createElement("div");
            const delBtn = document.createElement("button");
            delBtn.type = "button";
            delBtn.className = "btn-icon danger";
            delBtn.textContent = "✕";
            delBtn.title = "Slet booking";
            delBtn.addEventListener("click", () =>
              deleteBooking(item.id, index)
            );
            right.appendChild(delBtn);

            row.appendChild(left);
            row.appendChild(right);

            bookingList.appendChild(row);
          });
      }
    }

    function addBooking() {
      if (!state.selectedBookingItemId) return;
      const item = state.items.find(
        (i) => i.id === state.selectedBookingItemId
      );
      if (!item) return;

      const from = bookingFromInput.value;
      const to = bookingToInput.value;
      const note = bookingNoteInput.value.trim();

      if (!from || !to) {
        alert("Udfyld både fra- og til-dato.");
        return;
      }

      const fromDate = new Date(from);
      const toDate = new Date(to);
      if (toDate.getTime() < fromDate.getTime()) {
        alert("Til-dato kan ikke være før fra-dato.");
        return;
      }

      item.bookings = item.bookings || [];

      const overlaps = item.bookings.some((b) => {
        if (!b.from || !b.to) return false;
        const bFrom = new Date(b.from).getTime();
        const bTo = new Date(b.to).getTime();
        return fromDate.getTime() <= bTo && toDate.getTime() >= bFrom;
      });

      if (overlaps) {
        if (
          !confirm(
            "Der findes allerede en booking, der overlapper denne periode. Vil du tilføje alligevel?"
          )
        ) {
          return;
        }
      }

      item.bookings.push({ from, to, note });
      saveItems();
      renderList();
    }

    function deleteBooking(itemId, bookingIndex) {
      const item = state.items.find((i) => i.id === itemId);
      if (!item) return;
      if (!item.bookings || !item.bookings[bookingIndex]) return;

      if (!confirm("Er du sikker på, at du vil slette denne booking?")) return;

      item.bookings.splice(bookingIndex, 1);
      saveItems();
      renderList();
    }

    form.addEventListener("submit", (e) => {
      e.preventDefault();

      const id = itemIdInput.value || String(Date.now());
      const isNew = !itemIdInput.value;

      const existing = state.items.find((i) => i.id === id);
      const existingBookings = existing?.bookings || [];

      const newItem = {
        id,
        name: nameInput.value.trim(),
        category: categoryInput.value,
        location: locationInput.value.trim(),
        otherOwner: otherOwnerInput.value.trim(),
        quantity: Number(quantityInput.value) || 0,
        status: statusInput.value,
        responsible: responsibleInput.value.trim(),
        lastChecked: lastCheckedInput.value || "",
        notes: notesInput.value.trim(),
        bookings: existingBookings,
      };

      if (!newItem.name || !newItem.category) {
        alert("Udfyld mindst navn og kategori.");
        return;
      }

      if (isNew) {
        state.items.push(newItem);
      } else {
        const idx = state.items.findIndex((i) => i.id === id);
        if (idx !== -1) {
          state.items[idx] = newItem;
        } else {
          state.items.push(newItem);
        }
      }

      saveItems();
      renderList();
      clearForm();
    });

    resetFormBtn.addEventListener("click", () => {
      clearForm();
    });

    searchInput.addEventListener("input", () => {
      state.search = searchInput.value;
      renderList();
    });

    filterCategorySelect.addEventListener("change", () => {
      state.filterCategory = filterCategorySelect.value;
      renderList();
    });

    filterStatusSelect.addEventListener("change", () => {
      state.filterStatus = filterStatusSelect.value;
      renderList();
    });

    addBookingBtn.addEventListener("click", addBooking);
    closeBookingBtn.addEventListener("click", closeBookingPanel);

    // 🚀 Hent fra skyen ved load
    (async function init() {
      await loadItems();
      renderList();
    })();
  })();
</script>
