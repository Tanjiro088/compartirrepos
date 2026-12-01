<script setup>
import { ref, reactive, onMounted } from 'vue';
import axios from 'axios';
import { useGlobalStore } from '../stores/store.js';
import PageHeader from '../components/PageHeader.vue';
import DataTable from '../components/DataTable.vue';
import ModalBase from '../components/ModalBase.vue';
import StatusBadge from '../components/StatusBadge.vue';
import ToastNotification from '../components/ToastNotification.vue';

const global = useGlobalStore();
const API_URL = `${global.baseUrl}puestos`;
const toast = ref(null);

const puestos = ref([]);
const loading = ref(false);
const modal = ref(false);
const modalTitle = ref('');
const form = reactive({});

// Variables de estado para los filtros (Búsqueda por texto y Estado Activo/Inactivo)
const filtroBusqueda = ref('');
const filtroActivo = ref('');

const headers = ['Nombre', 'Nivel', 'Descripción', 'Estado', ''];

const load = async () => {
  loading.value = true;
  try {
    const { data } = await axios.get(API_URL, {
      params: {
        search: filtroBusqueda.value,
        activo: filtroActivo.value
      }
    });
    puestos.value = data;
  } catch (e) {
    toast.value?.apiErr(e);
  }
  loading.value = false;
};

const seed = (obj = {}) => {
  Object.keys(form).forEach((k) => delete form[k]);
  Object.assign(form, obj);
};

const nuevo = () => {
  modalTitle.value = 'Nuevo puesto';
  seed({ nombre: '', descripcion: '', nivel: 'Operativo', activo: true });
  modal.value = true;
};

const editar = (p) => {
  modalTitle.value = 'Editar puesto';
  seed({ ...p, activo: !!p.activo });
  modal.value = true;
};

const guardar = async () => {
  try {
    if (form.id_puesto) await axios.put(`${API_URL}/${form.id_puesto}`, form);
    else await axios.post(API_URL, form);
    toast.value.notify('Puesto guardado');
    modal.value = false;
    load();
  } catch (e) {
    toast.value.apiErr(e);
  }
};

const cambiarEstado = async (p) => {
  try {
    const { data } = await axios.delete(`${API_URL}/${p.id_puesto}`);
    p.activo = data.activo;
    toast.value.notify(data.message);
    load();
  } catch (err) {
    toast.value?.apiErr(err);
  }
};

onMounted(load);
</script>

<template>
  <section class="container-fluid py-4">
    <PageHeader title="Puestos" subtitle="Gestión de puestos de la empresa.">
      <template #action>
        <button class="btn btn-primary" @click="nuevo" data-testid="add-puesto-btn">
          <i class="bi bi-plus-lg me-1"></i>Nuevo puesto
        </button>
      </template>
    </PageHeader>

    <!-- Barra de búsqueda y Filtros de estado integrados -->
    <div class="mb-4">
      <div class="row g-3">
        <div class="col-12 col-md-8">
          <input 
            type="text" 
            class="form-control" 
            v-model="filtroBusqueda" 
            @input="load" 
            placeholder="Buscar por nombre o descripción del puesto..."
          >
        </div>
        <div class="col-12 col-md-4">
          <select class="form-select" v-model="filtroActivo" @change="load">
            <option value="">Todos los estados</option>
            <option value="1">Activos</option>
            <option value="0">Inactivos</option>
          </select>
        </div>
      </div>
    </div>

    <div v-if="loading" class="text-center py-5">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Cargando...</span>
      </div>
    </div>
    
    <DataTable v-else :headers="headers" :empty="!puestos.length" empty-text="Sin puestos">
      <tr v-for="p in puestos" :key="p.id_puesto">
        <td class="align-middle"><strong>{{ p.nombre }}</strong></td>
        <td class="align-middle">
          <StatusBadge variant="b-blue">{{ p.nivel }}</StatusBadge>
        </td>
        <td class="align-middle text-muted">{{ p.descripcion }}</td>
        <td class="align-middle">
          <StatusBadge :variant="p.activo ? 'b-green' : 'b-gray'">
            {{ p.activo ? 'Activo' : 'Inactivo' }}
          </StatusBadge>
        </td>
        <td class="align-middle text-end">
          <button class="btn btn-outline-secondary btn-sm me-1" @click="editar(p)">
            <i class="bi bi-pencil"></i>
          </button>
          <button 
            :class="['btn', 'btn-sm', p.activo ? 'btn-outline-danger' : 'btn-outline-success']" 
            @click="cambiarEstado(p)"
          >
            <i :class="['bi', p.activo ? 'bi-ban' : 'bi-check-lg']"></i>
          </button>
        </td>
      </tr>
    </DataTable>

    <ModalBase v-if="modal" :title="modalTitle" @close="modal = false" @save="guardar">
      <div class="row g-3">
        <div class="col-12">
          <label class="form-label">Nombre *</label>
          <input class="form-control" v-model="form.nombre" data-testid="puesto-nombre" />
        </div>
        <div class="col-12">
          <label class="form-label">Descripción</label>
          <input class="form-control" v-model="form.descripcion" />
        </div>
        <div class="col-12">
          <label class="form-label">Nivel</label>
          <select class="form-select" v-model="form.nivel">
            <option>Ejecutivo</option>
            <option>Gerencial</option>
            <option>Supervisor</option>
            <option>Operativo</option>
            <option>Administrativo</option>
          </select>
        </div>
      </div>
    </ModalBase>

    <ToastNotification ref="toast" />
  </section>
</template>