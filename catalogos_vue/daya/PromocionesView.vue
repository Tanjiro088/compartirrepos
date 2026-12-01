<script setup>
import { ref, reactive, computed, onMounted } from 'vue';
import axios from 'axios';
import { useGlobalStore } from '../stores/store.js';
import PageHeader from '../components/PageHeader.vue';
import DataTable from '../components/DataTable.vue';
import ModalBase from '../components/ModalBase.vue';
import StatusBadge from '../components/StatusBadge.vue';
import ToastNotification from '../components/ToastNotification.vue';

const global = useGlobalStore();
const API_URL = `${global.baseUrl}promociones`;
const toast = ref(null);

const promociones = ref([]);
const cat = reactive({ tipos_promocion: [], productos: [], sucursales: [] });
const loading = ref(false);
const modal = ref(false);
const modalTitle = ref('');
const form = reactive({});

// Selecciones múltiples y textos de búsqueda
const promoDias = ref([]);
const promoProd = ref([]);
const promoSuc = ref([]);
const buscarProducto = ref('');
const buscarSucursal = ref('');
const diasSemana = ['lunes', 'martes', 'miercoles', 'jueves', 'viernes', 'sabado', 'domingo'];

const headers = ['Nombre', 'Vigencia', 'Prioridad', 'Acumulable', 'Estado', ''];

const getProdId = (prod) => Number(prod?.id_producto ?? prod?.id);
const getSucId = (suc) => Number(suc?.id_sucursal ?? suc?.id);

const productosFiltrados = computed(() => {
  const term = buscarProducto.value.trim().toLowerCase();
  const lista = Array.isArray(cat.productos) ? cat.productos : [];
  if (!term) return lista;
  return lista.filter((prod) => String(prod.nombre || '').toLowerCase().includes(term));
});

const sucursalesFiltradas = computed(() => {
  const term = buscarSucursal.value.trim().toLowerCase();
  const lista = Array.isArray(cat.sucursales) ? cat.sucursales : [];
  if (!term) return lista;
  return lista.filter((s) => String(s.nombre || '').toLowerCase().includes(term));
});

const toggleDia = (dia) => {
  const idx = promoDias.value.indexOf(dia);
  if (idx >= 0) promoDias.value.splice(idx, 1);
  else promoDias.value.push(dia);
};

const toggleProd = (id) => {
  const numId = Number(id);
  if (Number.isNaN(numId)) return;
  const idx = promoProd.value.indexOf(numId);
  if (idx >= 0) promoProd.value.splice(idx, 1);
  else promoProd.value.push(numId);
};

const toggleSuc = (id) => {
  const numId = Number(id);
  if (Number.isNaN(numId)) return;
  const idx = promoSuc.value.indexOf(numId);
  if (idx >= 0) promoSuc.value.splice(idx, 1);
  else promoSuc.value.push(numId);
};

const loadCat = async () => {
  try {
    const { data } = await axios.get(`${global.baseUrl}catalogos`);
    Object.assign(cat, data);
  } catch (e) {
    toast.value?.apiErr(e);
  }
};

const load = async () => {
  loading.value = true;
  try {
    const { data } = await axios.get(API_URL);
    promociones.value = data;
  } catch (e) {
    toast.value?.apiErr(e);
  }
  loading.value = false;
};

const seed = (obj = {}) => {
  Object.keys(form).forEach((k) => delete form[k]);
  Object.assign(form, obj);
};

const nueva = async () => {
  if (!cat.productos?.length || !cat.sucursales?.length) {
    await loadCat();
  }
  promoDias.value = [];
  promoProd.value = [];
  promoSuc.value = [];
  buscarProducto.value = '';
  buscarSucursal.value = '';
  modalTitle.value = 'Nueva promoción';
  seed({
    nombre: '',
    descripcion: '',
    fecha_inicio: '',
    fecha_fin: '',
    prioridad: 1,
    acumulable: false,
    activa: true,
    id_tipo_promocion: '',
    porcentaje_descuento: 0,
    importe_descuento: 0,
    precio_especial: 0,
    cantidad_minima: 0,
    importe_minimo: 0,
  });
  modal.value = true;
};

const editar = async (p) => {
  try {
    if (!cat.productos?.length || !cat.sucursales?.length) {
      await loadCat();
    }
    const { data: d } = await axios.get(`${API_URL}/${p.id_promocion}`);
    const regla = (d.reglas && d.reglas[0]) || {};
    promoDias.value = d.dias
      ? Object.keys(d.dias).filter((k) => diasSemana.includes(k) && Boolean(d.dias[k]))
      : [];
    promoProd.value = (d.productos || []).map(Number).filter((n) => !Number.isNaN(n));
    promoSuc.value = (d.sucursales || []).map(Number).filter((n) => !Number.isNaN(n));
    buscarProducto.value = '';
    buscarSucursal.value = '';
    modalTitle.value = 'Editar promoción';
    seed({
      id_promocion: d.id_promocion,
      nombre: d.nombre,
      descripcion: d.descripcion,
      fecha_inicio: (d.fecha_inicio || '').replace(' ', 'T').substring(0, 16),
      fecha_fin: (d.fecha_fin || '').replace(' ', 'T').substring(0, 16),
      prioridad: d.prioridad,
      acumulable: Boolean(d.acumulable),
      activa: Boolean(d.activa),
      id_tipo_promocion: regla.id_tipo_promocion || '',
      porcentaje_descuento: regla.porcentaje_descuento || 0,
      importe_descuento: regla.importe_descuento || 0,
      precio_especial: regla.precio_especial || 0,
      cantidad_minima: regla.cantidad_minima || 0,
      importe_minimo: regla.importe_minimo || 0,
    });
    modal.value = true;
  } catch (e) {
    toast.value.apiErr(e);
  }
};

const guardar = async () => {
  try {
    const payload = {
      ...form,
      dias: [...promoDias.value],
      productos: promoProd.value.map(Number),
      sucursales: promoSuc.value.map(Number),
    };
    if (form.id_promocion) await axios.put(`${API_URL}/${form.id_promocion}`, payload);
    else await axios.post(API_URL, payload);
    toast.value.notify('Promoción guardada');
    modal.value = false;
    load();
  } catch (e) {
    toast.value.apiErr(e);
  }
};

const eliminar = async (p) => {
  if (!confirm('¿Eliminar promoción?')) return;
  try {
    await axios.delete(`${API_URL}/${p.id_promocion}`);
    toast.value.notify('Promoción eliminada');
    load();
  } catch (e) {
    toast.value.apiErr(e);
  }
};

onMounted(() => {
  loadCat();
  load();
});
</script>

<template>
  <section class="container-fluid py-4">
    <PageHeader title="Promociones" subtitle="Descuentos, 2x1, volumen, precio especial · por productos, sucursales y días.">
      <template #action>
        <button class="btn btn-primary d-inline-flex align-items-center gap-2" @click="nueva" data-testid="add-promo-btn">
          <i class="bi bi-plus-lg"></i> Nueva promoción
        </button>
      </template>
    </PageHeader>

    <div v-if="loading" class="text-center py-5">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Cargando...</span>
      </div>
    </div>

    <DataTable v-else :headers="headers" :empty="!promociones.length" empty-text="Sin promociones">
      <tr v-for="p in promociones" :key="p.id_promocion">
        <td class="align-middle">
          <div class="fw-semibold">{{ p.nombre }}</div>
          <div class="text-muted small">{{ p.descripcion }}</div>
        </td>
        <td class="align-middle text-muted small">
          {{ (p.fecha_inicio || '').substring(0, 10) }} → {{ (p.fecha_fin || '').substring(0, 10) }}
        </td>
        <td class="align-middle">{{ p.prioridad }}</td>
        <td class="align-middle">{{ p.acumulable ? 'Sí' : 'No' }}</td>
        <td class="align-middle">
          <StatusBadge :variant="p.activa ? 'b-green' : 'b-gray'">{{ p.activa ? 'Activa' : 'Inactiva' }}</StatusBadge>
        </td>
        <td class="align-middle text-end">
          <button class="btn btn-outline-secondary btn-sm me-1" @click="editar(p)" data-testid="edit-promo-btn">
            <i class="bi bi-pencil"></i>
          </button>
          <button class="btn btn-outline-danger btn-sm" @click="eliminar(p)">
            <i class="bi bi-trash"></i>
          </button>
        </td>
      </tr>
    </DataTable>

    <ModalBase v-if="modal" :title="modalTitle" big @close="modal = false" @save="guardar">
      <div class="row g-3">
        <div class="col-12">
          <label class="form-label fw-semibold">Nombre *</label>
          <input type="text" class="form-control" v-model="form.nombre" />
        </div>
        <div class="col-12">
          <label class="form-label fw-semibold">Descripción</label>
          <input type="text" class="form-control" v-model="form.descripcion" />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Inicio *</label>
          <input type="datetime-local" class="form-control" v-model="form.fecha_inicio" />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Fin *</label>
          <input type="datetime-local" class="form-control" v-model="form.fecha_fin" />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Tipo *</label>
          <select class="form-select" v-model="form.id_tipo_promocion">
            <option value="">—</option>
            <option v-for="t in cat.tipos_promocion" :key="t.id_tipo_promocion" :value="t.id_tipo_promocion">{{ t.nombre }}</option>
          </select>
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Prioridad</label>
          <input type="number" class="form-control" v-model="form.prioridad" />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">% Descuento</label>
          <input type="number" step="0.01" class="form-control" v-model="form.porcentaje_descuento" />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Importe descuento</label>
          <input type="number" step="0.01" class="form-control" v-model="form.importe_descuento" />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Precio especial</label>
          <input type="number" step="0.01" class="form-control" v-model="form.precio_especial" />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Cant. mínima</label>
          <input type="number" step="0.01" class="form-control" v-model="form.cantidad_minima" />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Acumulable</label>
          <select class="form-select" v-model="form.acumulable">
            <option :value="false">No</option>
            <option :value="true">Sí</option>
          </select>
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Activa</label>
          <select class="form-select" v-model="form.activa">
            <option :value="true">Sí</option>
            <option :value="false">No</option>
          </select>
        </div>

        <!-- Días de aplicación -->
        <div class="col-12">
          <label class="form-label fw-semibold d-block">Días de aplicación</label>
          <div class="d-flex flex-wrap gap-2">
            <button
              v-for="d in diasSemana"
              :key="d"
              type="button"
              class="btn btn-sm rounded-pill px-3 chip-opcion"
              :class="{ activo: promoDias.includes(d) }"
              @click="toggleDia(d)"
            >
              {{ d }}
            </button>
          </div>
        </div>

        <!-- Productos incluidos con buscador -->
        <div class="col-12">
          <div class="d-flex justify-content-between align-items-center mb-2">
            <label class="form-label fw-semibold mb-0">
              Productos incluidos ({{ promoProd.length }} seleccionados)
            </label>
            <button
              v-if="promoProd.length"
              type="button"
              class="btn btn-link btn-sm p-0 text-decoration-none"
              @click="promoProd = []"
            >
              Limpiar selección
            </button>
          </div>
          <input
            type="text"
            class="form-control form-control-sm mb-2"
            v-model="buscarProducto"
            placeholder="Buscar producto..."
          />
          <div class="d-flex flex-wrap gap-2 p-2 border rounded bg-light" style="max-height: 180px; overflow-y: auto;">
            <button
              v-for="prod in productosFiltrados"
              :key="getProdId(prod)"
              type="button"
              class="btn btn-sm rounded-pill px-3 chip-opcion"
              :class="{ activo: promoProd.includes(getProdId(prod)) }"
              @click="toggleProd(getProdId(prod))"
            >
              {{ prod.nombre }}
            </button>
            <span v-if="!productosFiltrados.length" class="text-muted small py-1">
              No se encontraron productos.
            </span>
          </div>
        </div>

        <!-- Sucursales con buscador -->
        <div class="col-12">
          <div class="d-flex justify-content-between align-items-center mb-2">
            <label class="form-label fw-semibold mb-0">
              Sucursales ({{ promoSuc.length }} seleccionadas)
            </label>
            <button
              v-if="promoSuc.length"
              type="button"
              class="btn btn-link btn-sm p-0 text-decoration-none"
              @click="promoSuc = []"
            >
              Limpiar selección
            </button>
          </div>
          <input
            type="text"
            class="form-control form-control-sm mb-2"
            v-model="buscarSucursal"
            placeholder="Buscar sucursal..."
          />
          <div class="d-flex flex-wrap gap-2 p-2 border rounded bg-light" style="max-height: 150px; overflow-y: auto;">
            <button
              v-for="s in sucursalesFiltradas"
              :key="getSucId(s)"
              type="button"
              class="btn btn-sm rounded-pill px-3 chip-opcion"
              :class="{ activo: promoSuc.includes(getSucId(s)) }"
              @click="toggleSuc(getSucId(s))"
            >
              {{ s.nombre }}
            </button>
            <span v-if="!sucursalesFiltradas.length" class="text-muted small py-1">
              No se encontraron sucursales.
            </span>
          </div>
        </div>
      </div>
    </ModalBase>

    <ToastNotification ref="toast" />
  </section>
</template>

<style scoped>
.chip-opcion {
  background-color: #ffffff;
  color: #212529;
  border: 1px solid #ced4da;
  transition: background-color 0.15s ease, color 0.15s ease, border-color 0.15s ease;
}

.chip-opcion:hover {
  background-color: #cfe2ff;
  color: #052c65;
  border-color: #9ec5fe;
}

.chip-opcion.activo {
  background-color: #0d6efd;
  color: #ffffff;
  border-color: #0d6efd;
  font-weight: 500;
}

.chip-opcion.activo:hover {
  background-color: #0b5ed7;
  color: #ffffff;
  border-color: #0a58ca;
}
</style>