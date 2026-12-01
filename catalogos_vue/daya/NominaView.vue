<script setup>
import { ref, reactive, computed, onMounted } from 'vue';
import axios from 'axios';
import { jsPDF } from 'jspdf';
import { money } from '../helpers';
import { useGlobalStore } from '../stores/store.js';
import PageHeader from '../components/PageHeader.vue';
import DataTable from '../components/DataTable.vue';
import ModalBase from '../components/ModalBase.vue';
import StatusBadge from '../components/StatusBadge.vue';
import TableToolbar from '../components/TableToolbar.vue';
import ToastNotification from '../components/ToastNotification.vue';

const global = useGlobalStore();
const API_URL = `${global.baseUrl}nominas`;
const toast = ref(null);

const nominas = ref([]);
const cat = reactive({ usuarios: [], formas_pago: [] });
const loading = ref(false);
const modal = ref(false);
const modalTitle = ref('');
const form = reactive({});

// Estado para el modal de pago
const pagoModal = ref(false);
const pagoForm = reactive({ id_nomina: null, id_forma_pago: '', referencia: '', observaciones: '' });

const headers = ['Empleado', 'Periodo', 'Ingresos', 'Descuentos', 'Neto', 'Estado', ''];

// Búsqueda y filtro por estado.
const q = ref('');
const estadoFilter = ref('');
const estadosNomina = [
  { value: 'generada', label: 'Generada' },
  { value: 'pagada', label: 'Pagada' },
  { value: 'anulada', label: 'Anulada' },
];

const nominasFiltradas = computed(() => {
  const term = q.value.trim().toLowerCase();
  return nominas.value.filter((n) => {
    const coincide = !term || [n.empleado, n.numero_empleado, n.periodo]
      .some((v) => String(v || '').toLowerCase().includes(term));
    const estadoOk = !estadoFilter.value || n.estado === estadoFilter.value;
    return coincide && estadoOk;
  });
});

// Limpia el cero inicial al enfocar o al empezar a teclear un dígito/punto
const limpiarCero = (campo) => {
  const val = form[campo];
  if (val === 0 || val === '0' || val === '0.00' || Number(val) === 0) {
    form[campo] = '';
  }
};

const manejarKeydownNumero = (campo, event) => {
  if (/^[0-9.]$/.test(event.key)) {
    limpiarCero(campo);
  }
};

// Restaura a 0 si el campo queda vacío al perder el foco
const normalizarCero = (campo) => {
  if (form[campo] === '' || form[campo] === null || form[campo] === undefined || Number.isNaN(Number(form[campo]))) {
    form[campo] = 0;
  }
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
    nominas.value = data;
  } catch (e) {
    toast.value?.apiErr(e);
  }
  loading.value = false;
};

const verNomina = async (n) => {
  try {
    const { data: d } = await axios.get(`${API_URL}/${n.id_nomina}`);
    Object.keys(form).forEach((k) => delete form[k]);
    Object.assign(form, {
      ...d,
      bonificaciones: Number(d.bonificaciones || 0),
      comisiones: Number(d.comisiones || 0),
      horas_extras: Number(d.horas_extras || 0),
      otros_ingresos: Number(d.otros_ingresos || 0),
      descuentos_legales: Number(d.descuentos_legales || 0),
      otros_descuentos: Number(d.otros_descuentos || 0),
    });
    modalTitle.value = 'Nómina · ' + (n.empleado || '');
    modal.value = true;
  } catch (e) {
    toast.value.apiErr(e);
  }
};

const guardar = async () => {
  try {
    const payload = {
      ...form,
      dias_laborados: form.dias_laborados === '' ? 0 : Number(form.dias_laborados ?? 0),
      bonificaciones: form.bonificaciones === '' ? 0 : Number(form.bonificaciones ?? 0),
      comisiones: form.comisiones === '' ? 0 : Number(form.comisiones ?? 0),
      horas_extras: form.horas_extras === '' ? 0 : Number(form.horas_extras ?? 0),
      otros_ingresos: form.otros_ingresos === '' ? 0 : Number(form.otros_ingresos ?? 0),
      descuentos_legales: form.descuentos_legales === '' ? 0 : Number(form.descuentos_legales ?? 0),
      otros_descuentos: form.otros_descuentos === '' ? 0 : Number(form.otros_descuentos ?? 0),
    };
    await axios.put(`${API_URL}/${form.id_nomina}`, payload);
    toast.value.notify('Nómina actualizada');
    modal.value = false;
    load();
  } catch (e) {
    toast.value.apiErr(e);
  }
};

const abrirModalPago = (n) => {
  pagoForm.id_nomina = n.id_nomina;
  pagoForm.id_forma_pago = cat.formas_pago[0]?.id_forma_pago || '';
  pagoForm.referencia = 'PAGO-' + n.id_nomina;
  pagoForm.observaciones = '';
  pagoModal.value = true;
};

const confirmarPago = async () => {
  try {
    await axios.post(`${API_URL}/${pagoForm.id_nomina}/pagar`, {
      id_forma_pago: pagoForm.id_forma_pago,
      id_usuario: cat.usuarios[0]?.id_usuario || null,
      referencia: pagoForm.referencia,
      observaciones: pagoForm.observaciones,
    });
    toast.value.notify('Nómina pagada y registrada en el historial');
    pagoModal.value = false;
    load();
  } catch (e) {
    console.error('Detalle del error del servidor:', e.response?.data || e.message);
    toast.value.apiErr(e);
  }
};

const reciboNomina = async (n) => {
  try {
    const { data: d } = await axios.get(`${API_URL}/${n.id_nomina}`);
    const doc = new jsPDF();
    const L = 18;
    let y = 20;
    doc.setFillColor(47, 111, 91);
    doc.rect(0, 0, 210, 26, 'F');
    doc.setTextColor(255);
    doc.setFont('helvetica', 'bold');
    doc.setFontSize(16);
    doc.text('POS', L, 15);
    doc.setFontSize(10);
    doc.setFont('helvetica', 'normal');
    doc.text('Recibo de Nómina', L, 21);
    doc.setTextColor(30);
    y = 38;
    doc.setFontSize(11);
    doc.setFont('helvetica', 'bold');
    doc.text(`Empleado: ${n.empleado || ''}`, L, y);
    y += 6;
    doc.setFont('helvetica', 'normal');
    doc.text(`N° Empleado: ${n.numero_empleado || '—'}`, L, y);
    doc.text(`Periodo: ${d.periodo}`, 120, y);
    y += 6;
    doc.text(`Fecha de pago: ${d.fecha_pago}`, L, y);
    doc.text(`Estado: ${d.estado}`, 120, y);
    y += 6;
    doc.text(`Recibo N°: NOM-${String(d.id_nomina).padStart(5, '0')}`, L, y);
    y += 10;
    doc.setDrawColor(220);
    doc.line(L, y, 192, y);
    y += 8;
    const row = (a, b, neg) => {
      doc.setFont('helvetica', 'normal');
      doc.setTextColor(neg ? 192 : 30, neg ? 57 : 30, neg ? 44 : 30);
      doc.text(a, L, y);
      doc.text((neg ? '-$' : '$') + Number(b || 0).toLocaleString('es-MX', { minimumFractionDigits: 2 }), 192, y, { align: 'right' });
      doc.setTextColor(30);
      y += 6;
    };
    doc.setFont('helvetica', 'bold');
    doc.text('PERCEPCIONES', L, y);
    y += 6;
    row('Salario base', d.salario_base);
    if (+d.bonificaciones) row('Bonificaciones', d.bonificaciones);
    if (+d.comisiones) row('Comisiones', d.comisiones);
    if (+d.horas_extras) row('Horas extras', d.horas_extras);
    if (+d.otros_ingresos) row('Otros ingresos', d.otros_ingresos);
    doc.setFont('helvetica', 'bold');
    row('Total ingresos', d.total_ingresos);
    y += 2;
    doc.setFont('helvetica', 'bold');
    doc.text('DEDUCCIONES', L, y);
    y += 6;
    if (+d.descuentos_legales) row('ISR / legales', d.descuentos_legales, true);
    if (+d.descuentos_prestamos) row('Préstamos', d.descuentos_prestamos, true);
    if (+d.descuentos_anticipos) row('Anticipos', d.descuentos_anticipos, true);
    if (+d.otros_descuentos) row('Otros descuentos', d.otros_descuentos, true);
    doc.setFont('helvetica', 'bold');
    row('Total descuentos', d.total_descuentos, true);
    y += 4;
    doc.setDrawColor(220);
    doc.line(L, y, 192, y);
    y += 9;
    doc.setFillColor(234, 243, 239);
    doc.rect(L, y - 6, 174, 11, 'F');
    doc.setFont('helvetica', 'bold');
    doc.setFontSize(13);
    doc.setTextColor(47, 111, 91);
    doc.text('NETO A PAGAR', L + 3, y + 1);
    doc.text('$' + Number(d.total_neto).toLocaleString('es-MX', { minimumFractionDigits: 2 }), 189, y + 1, { align: 'right' });
    doc.setTextColor(120);
    doc.setFontSize(8);
    doc.setFont('helvetica', 'normal');
    doc.text('Documento generado por POS · ' + new Date().toLocaleString('es-MX'), L, 285);
    doc.save(`recibo_nomina_${d.id_nomina}.pdf`);
    toast.value.notify('Recibo PDF generado');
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
    <PageHeader title="Nómina" subtitle="Una nómina por empleado. Anticipos y préstamos se reflejan automáticamente." />

    <div v-if="loading" class="text-center py-5">
      <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Cargando...</span>
      </div>
    </div>

    <template v-else>
      <TableToolbar
        v-model:search="q"
        v-model:estado="estadoFilter"
        placeholder="Buscar por empleado, N° o periodo…"
        :estados="estadosNomina"
        id-prefix="nominas"
      />
      <DataTable :headers="headers" :empty="!nominasFiltradas.length" empty-text="Sin nóminas">
        <tr v-for="n in nominasFiltradas" :key="n.id_nomina">
          <td class="align-middle">
            <div class="fw-semibold">{{ n.empleado }}</div>
            <div class="text-muted small">{{ n.numero_empleado }}</div>
          </td>
          <td class="align-middle">{{ n.periodo }}</td>
          <td class="align-middle text-center fw-semibold">{{ money(n.total_ingresos) }}</td>
          <td class="align-middle text-center text-danger fw-semibold">{{ money(n.total_descuentos) }}</td>
          <td class="align-middle text-center fw-bold">{{ money(n.total_neto) }}</td>
          <td class="align-middle text-center"><StatusBadge :estado="n.estado" /></td>
          <td class="align-middle text-end">
            <button
              class="btn btn-outline-secondary btn-sm me-1 d-inline-flex align-items-center gap-1"
              :disabled="n.estado === 'pagada' || n.estado === 'anulada'"
              @click="verNomina(n)"
            >
              <i class="bi bi-pencil-square"></i> Ajustar
            </button>
            <button
              v-if="n.estado === 'pagada'"
              class="btn btn-outline-secondary btn-sm me-1 d-inline-flex align-items-center gap-1"
              @click="reciboNomina(n)"
              data-testid="recibo-btn"
            >
              <i class="bi bi-file-earmark-pdf"></i> Recibo
            </button>
            <button
              class="btn btn-sm btn-primary d-inline-flex align-items-center gap-1"
              :disabled="n.estado === 'pagada' || n.estado === 'anulada'"
              @click="abrirModalPago(n)"
            >
              <i class="bi bi-check2"></i> Pagar
            </button>
          </td>
        </tr>
      </DataTable>
    </template>

    <!-- Modal de Ajuste de Nómina -->
    <ModalBase v-if="modal" :title="modalTitle" big @close="modal = false" @save="guardar">
      <div class="row g-3">
        <div class="col-md-6">
          <label class="form-label fw-semibold">Periodo</label>
          <input type="text" class="form-control" v-model="form.periodo" />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Días laborados</label>
          <input
            type="number"
            class="form-control"
            v-model="form.dias_laborados"
            @focus="limpiarCero('dias_laborados')"
            @keydown="manejarKeydownNumero('dias_laborados', $event)"
            @blur="normalizarCero('dias_laborados')"
          />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Salario base</label>
          <input type="text" class="form-control" :value="money(form.salario_base)" disabled />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Bonificaciones</label>
          <input
            type="number"
            step="0.01"
            class="form-control"
            v-model="form.bonificaciones"
            @focus="limpiarCero('bonificaciones')"
            @keydown="manejarKeydownNumero('bonificaciones', $event)"
            @blur="normalizarCero('bonificaciones')"
          />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Comisiones</label>
          <input
            type="number"
            step="0.01"
            class="form-control"
            v-model="form.comisiones"
            @focus="limpiarCero('comisiones')"
            @keydown="manejarKeydownNumero('comisiones', $event)"
            @blur="normalizarCero('comisiones')"
          />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Horas extras</label>
          <input
            type="number"
            step="0.01"
            class="form-control"
            v-model="form.horas_extras"
            @focus="limpiarCero('horas_extras')"
            @keydown="manejarKeydownNumero('horas_extras', $event)"
            @blur="normalizarCero('horas_extras')"
          />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Otros ingresos</label>
          <input
            type="number"
            step="0.01"
            class="form-control"
            v-model="form.otros_ingresos"
            @focus="limpiarCero('otros_ingresos')"
            @keydown="manejarKeydownNumero('otros_ingresos', $event)"
            @blur="normalizarCero('otros_ingresos')"
          />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Descuentos legales (ISR)</label>
          <input
            type="number"
            step="0.01"
            class="form-control"
            v-model="form.descuentos_legales"
            @focus="limpiarCero('descuentos_legales')"
            @keydown="manejarKeydownNumero('descuentos_legales', $event)"
            @blur="normalizarCero('descuentos_legales')"
          />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Desc. préstamos (auto)</label>
          <input type="text" class="form-control" :value="money(form.descuentos_prestamos)" disabled />
        </div>
        <div class="col-md-6">
          <label class="form-label fw-semibold">Desc. anticipos (auto)</label>
          <input type="text" class="form-control" :value="money(form.descuentos_anticipos)" disabled />
        </div>
        <div class="col-12">
          <label class="form-label fw-semibold">Observaciones</label>
          <textarea class="form-control" v-model="form.observaciones" rows="2"></textarea>
        </div>
      </div>
    </ModalBase>

    <!-- Modal para Registrar Pago de Nómina -->
    <ModalBase v-if="pagoModal" title="Registrar pago de nómina" @close="pagoModal = false" @save="confirmarPago">
      <div class="row g-3">
        <div class="col-12">
          <label class="form-label fw-semibold">Forma de pago *</label>
          <select class="form-select" v-model="pagoForm.id_forma_pago">
            <option v-for="fp in cat.formas_pago" :key="fp.id_forma_pago" :value="fp.id_forma_pago">
              {{ fp.nombre ?? fp.descripcion ?? 'Forma ' + fp.id_forma_pago }}
            </option>
          </select>
        </div>
        <div class="col-12">
          <label class="form-label fw-semibold">Referencia / Comprobante *</label>
          <input type="text" class="form-control" v-model="pagoForm.referencia" placeholder="Ej. Folio SPEI o número de cheque" />
        </div>
        <div class="col-12">
          <label class="form-label fw-semibold">Observaciones</label>
          <textarea class="form-control" v-model="pagoForm.observaciones" rows="2" placeholder="Notas adicionales del pago..."></textarea>
        </div>
      </div>
    </ModalBase>

    <ToastNotification ref="toast" />
  </section>
</template>

<style scoped>
:deep(table thead th:nth-child(3)),
:deep(table thead th:nth-child(4)),
:deep(table thead th:nth-child(5)),
:deep(table thead th:nth-child(6)) {
  text-align: center;
}
</style>